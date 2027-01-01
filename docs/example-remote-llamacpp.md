# Example: extraction on a remote llama.cpp GPU box through an Ollama-API shim

memgarden talks to an Ollama-style API (`[ollama] base_url`). This is how one installation runs extraction on a
separate LAN machine with a bigger GPU — an AMD Radeon AI PRO R9700 (32 GB) serving llama.cpp's OpenAI-compatible
`llama-server` — while the workstation keeps its own GPU free. It has been running this way since September 2026.

```
memgardend ──Ollama API──▶ shim 127.0.0.1:11435 ──OpenAI /v1/chat/completions──▶ llama-server on the GPU box :8080
                               │
                               └─ box detached, unreachable or erroring ──▶ local Ollama 127.0.0.1:11434 (fallback)
```

The shim is a single stdlib-only Python file: `memgarden-shim.py` in
[ohora23/local-llm-toolkit](https://github.com/ohora23/local-llm-toolkit). It runs as a user systemd service.

## Setup

```toml
# ~/.config/memgarden/config.toml
[ollama]
base_url = "http://127.0.0.1:11435"   # the shim, not Ollama itself
model = "qwen3-30b-a3b-cpu4:latest"    # used only when the shim falls back to the local Ollama
```

```ini
# ~/.config/systemd/user/llm-memgarden-shim.service (excerpt)
[Service]
ExecStart=/usr/bin/python3 %h/local-llm-toolkit/memgarden-shim.py
Environment=HRVL_URL=http://gpu-box.local:8080
# Only for models that ignore enable_thinking (see below):
# Environment=SHIM_REASONING_EFFORT=low
```

What the shim does on each `/api/generate` call:

- translates it to `/v1/chat/completions`, turning memgarden's `format` JSON schema into `response_format`
  (`json_schema`), so llama.cpp enforces the schema with a grammar;
- turns thinking off (`chat_template_kwargs.enable_thinking=false`) for hybrid-thinking models;
- pins every request to one server slot (`id_slot: 2`);
- answers `/api/version` and `/api/ps` itself while the box is in use, so memgarden's health prober reports
  `ready`;
- falls back to the local Ollama untouched when the box is detached, down or returns an error, and stays local for
  60 s after a failure instead of flip-flopping.

## Lessons from running it

| Issue | What happened | Fix in the shim |
|---|---|---|
| Background traffic evicted agent caches | ~300 extraction calls a day landed on whichever slot was free and pushed out the prompt cache of long coding sessions on the same server | Pin extraction to one slot (`id_slot: 2`); a busy slot just queues |
| Schema too large for a grammar | llama.cpp could not build a grammar for a `maxLength` of 2000 | Clamp schema string `maxLength` to 1500 |
| Repetition loops | Ollama applies `repeat_penalty` 1.1 by default, llama.cpp 1.0; schema-constrained output looped on "one phrase repeated" | Forward `repeat_penalty` (default 1.1) |
| Client hang-up counted as a server failure | A closed connection was read as "box failed" and forced 60 s of local fallback | Write the reply outside the error handler |
| Model ignores `enable_thinking` | Muse Glimmer 1.5 thinks at its default effort and spent the whole 4,096-token budget before the JSON | `SHIM_REASONING_EFFORT=low` adds `reasoning_effort`; only set it for such models (Qwen answers HTTP 500 to that field) |
| Small budgets still cut off | Even at `low`, Glimmer thinks first: dedup (256 tokens) and consolidation batches (1,536) ended with `finish=length` (6 of 262 calls) | With `SHIM_REASONING_EFFORT` set, add `SHIM_THINK_HEADROOM` (default 1,024) to `max_tokens` |

## Measured

- **Remote GPU vs local CPU fallback** (Qwen3.6-35B-A3B): median 10 s per extraction call on the box vs about
  278 s on the workstation's CPU Ollama path — 27× slower. At ~1,000 calls a week the fallback would occupy the
  workstation CPU for about 77 h a week, so keep the box attached.
- **Muse Glimmer 1.5 (llama.cpp Vulkan, 2026-12):** 2,143 calls in about two days, mean 38.6 s (Qwen4 on the same
  box: ~14 s), all `retain` jobs done. After the headroom change, 38 of 1,834 calls still hit `length`; all were
  256-token dedup judgements, which memgarden treats as "keep", so duplicates can remain but nothing is lost.
- **Ora-compressed Glimmer 2.5bpw GGUF + DFlash drafter (2027-01):** a schema extraction call in 7.1 s.

## When you switch the served model

1. If the new model ignores `enable_thinking`, set `SHIM_REASONING_EFFORT=low` (a systemd drop-in is easiest)
   and restart the shim; remove it again when you go back to a Qwen-style model.
2. Send a test call through the shim and check `done_reason` is `stop` and the response parses as JSON:

   ```bash
   curl -s http://127.0.0.1:11435/api/generate -d '{"model":"x","stream":false,
     "prompt":"Return JSON with key ok=true",
     "format":{"type":"object","properties":{"ok":{"type":"boolean"}},"required":["ok"]},
     "options":{"num_predict":256}}'
   ```

3. Watch `journalctl --user -u llm-memgarden-shim`: `hrvl generate … stop` is healthy, `length` means the budget
   was too small, `falling back to local ollama` names the server error.
