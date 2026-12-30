# basalt-config

My master config for [Basalt](https://github.com/jesdga95/basalt) — the
local NVFP4 inference engine serving five models from one server on a
single RTX 5070 Ti 16 GB (Blackwell sm_120), 32 GB RAM.

## What this is

`basalt_config.json` is a **JSONC** file: the comments are functional —
Basalt reads them, and the file is designed to be used as-is. It carries
a section index (`[1A]`–`[6]`), per-model blocks, sampling/context/KV
tuning, speculative decoding, expert placement, and troubleshooting
notes.

## Models referenced

The config expects these files in a `models/` folder beside it
(Basalt will not start if any are missing):

- `Qwen4-35B-A3B-NVFP4.basalt`
- `Gemma-4-26B-A4B-it-NVFP4-F8.basalt`
- `Qwen4-35B-A3B-Unbound-NVFP4.basalt`
- `Inkling-2-Mini-NVFP4-MX8.basalt`
- `Muse-Glimmer-1.5-30B-Unbound-STQ-3.00bpw-Attn3.50.basalt`

Served over an OpenAI-compatible API on `http://127.0.0.1:1919/v1`
(one model loaded at a time; 131072-token context limit).

## Notes if you reuse this

- Adjust the absolute paths (`/home/Architect/...`) to your own layout.
- Model files are not included — they are multi-GB quants.
- Context is pinned at 131072; if you raise it, the aux-compression
  context must rise too (VRAM ceiling on 16 GB cards).
- The config was hand-tuned; regenerate only with care.
