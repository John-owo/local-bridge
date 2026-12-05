# local-bridge operations

Reference machine (measured 2026-10-23): Windows 11, RX 9070 XT 16 GB, i5-12600K, 40 GB RAM, models on XPG GAMMIX
S70 Pro (E:), system drive Intel 660p QLC (C:), page files 32-48 GB on C: and E:, OpenCode 1.18.30.

## Profiles and server control

`local-bridge.config.json` holds named backend profiles; `"profile"` is the default, `--profile NAME` or
`LOCAL_BRIDGE_PROFILE` overrides it per command.

| Profile | Model | Server | Endpoint | Status |
|---|---|---|---|---|
| `qwen4` (installed default since 2026-12-05) | Qwen4-35B-A3B UD-IQ4_XS + MTP | Strata 0.2.26 / engine 0.1.74 HIP, via a Python launcher (below) | `http://127.0.0.1:1234/v1` | installed |
| `qwen4-llamacpp` | Qwen4-35B-A3B UD-IQ4_XS | llama-server b12977 Vulkan | `http://127.0.0.1:1234/v1` | installed (fallback) |
| `qwen4-uncensored` | Qwen4-35B-A3B Uncensored AD-IQ4_XS (AtomicChat) + MTP | Strata, same launcher, own run config | `http://127.0.0.1:1234/v1` | installed |
| `qwen27b` | Qwen3.8-27B UD-IQ3_XXS (10.9 GB) | llama-server from LM Studio's Vulkan runtime 2.37.0 | `http://127.0.0.1:1234/v1` | model removed 2026-12-05 |
| `flash-next` | Qwen3.8-Flash-Next Coder IQ1_M via Strata | `strata launch` | `http://127.0.0.1:8080/v1` | **removed 2026-10-23 to free E:**; reinstall first (see below) |

| Action | Command |
|---|---|
| Status (and any GPU server running) | `python BRIDGE server status` |
| Start / stop the active profile's server | `python BRIDGE server start` / `python BRIDGE server stop` |
| Use another profile once | `python BRIDGE --profile flash-next server start` |
| Server log (process profiles) | `<state_dir>\server-<profile>.log` |

`server start` launches a process profile's server detached (it survives the calling shell) and records its pid in
`<state_dir>\server-<profile>.json`; `server stop` kills only that recorded pid after checking the image name.
Only one GPU model server at a time: `server start` refuses while llama-server, Strata, Ollama or LM Studio runs.
Do not run `E:\LLM\start-server.ps1` and the bridge's server together; both use port 1234.

## qwen27b: memory tuning

The old `start-server.ps1` flags let llama-server grow under agent load to 20.2 GB committed / 17.8 GB resident,
leaving 2.7 GB of RAM free. Measured with the same benchmark load (`bench/llama_mem.py`, `load_probe`):

| Flags (on top of start-server.ps1) | Committed | Resident RAM | Free RAM (min) | VRAM | Notes |
|---|---|---|---|---|---|
| none | 20.2 GB | 17.8 GB | 2.7 GB | 11.4 GB | 4 slots share one 32K KV cache ("failed to find free space" under load) |
| `--no-mmap --cache-ram 0` | 19.1 | 7.2 | 13.1 | 11.4 | |
| **`--load-mode none --cache-ram 0 -np 1`** | **16.2** | **5.7** | **14.8** | **10.0** | the profile default |
| ROCm 2.41 runtime, no flags (idle) | 10.7 | 10.2 | 8.3 | 10.8 | generation 22 vs 31 tok/s: not used |

What each flag removes: `--load-mode none` (the non-deprecated form of `--no-mmap`) reads the weights instead of
mapping the file, so the 11 GB model no longer sits in RAM as file cache after it is copied to VRAM;
`--cache-ram 0` disables the host prompt cache (default 8 GiB); `-np 1` drops three idle slots' host buffers. Speed is
unchanged (about 27-31 tok/s generation, 880-940 tok/s prompt reading). With one slot, concurrent dispatches queue.

`--chat-template-kwargs '{"enable_thinking":false}'` logs a deprecation warning (use `--reasoning off`); it is kept
because it is the switch verified to disable this model's thinking. Re-test before changing it.

## Benchmarks (bench/run_bench.py, automatic grading)

| Backend | review | bugfix | testgen | explore | hard | mean | task time |
|---|---|---|---|---|---|---|---|
| 27B, original flags (2 reps, 2026-10-22) | 1.00 | 1.00 | 0.90 | 1.00 | 1.00 | 0.98 | 29-171 s |
| **27B, tuned profile (2 reps)** | 0.67* | 1.00 | 1.00 | 1.00 | 1.00 | 0.93 | 40-497 s |
| Flash Next Coder, 12 GiB RAM tier (2 reps) | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 61-443 s |

\* The review miss is the same ambiguous item (`remove()` accepts negative quantities). It appeared after the worker
prompt started asking for concise answers; the prompt now says concise must not mean selective, and three reruns
caught it 2 of 3 times (about 60 s each). Single benchmark runs vary: treat differences under one case as noise.

Choice: 27B is the default because tasks finish 2-3x sooner than on Flash Next at similar quality, it is stable
(mature llama.cpp) and its VRAM-resident model barely touches the SSD. Switch to Flash Next if the 27B keeps failing
real tasks.

Bridge fixes found by these runs: the worker prompt no longer names OpenCode's undeclared `list` tool; answers keep
every step's text (a model wrote its answer, made one more tool call and closed with "findings stand as above");
runs that hit the step cap (one 27B review re-read the same file 74 times) end as `FAILED_STEP_LIMIT` instead of
`SUCCESS`; an unparsed tool call as the answer is `FAILED_OUTPUT`.

## Qwen4-35B-A3B (2026-12-05)

The settings that work as a worker are: thinking on at low effort, the model card's thinking sampling, and a 16K output
limit. With thinking off, Qwen4 makes tool calls without writing any text between them and often never closes the task:
6 of 30 runs on llama.cpp and Strata kept calling tools until the step cap. Its template also rejects `medium`, so the
profile maps it with `"efforts": {"medium": "low"}`.

| Qwen4 UD-IQ4_XS on llama.cpp b12977 | runs | mean | runs at the step cap | task time |
|---|---|---|---|---|
| thinking off, temp 0.7, presence 1.5, output 4096 | 10 | 0.80 | 3 | 50-670 s |
| thinking low, temp 1.0, top-p 0.95, presence 0, output 4096 | 15 | 0.71 | 0 (5 ran out of output while thinking) | 48-166 s |
| **thinking low, same sampling, output 16384** | 15 | **0.96** | 0 (at most 7 steps) | 55-543 s |

Example profile (`--n-cpu-moe 32` fits about 12 GB of free VRAM; lower it when more is free):

```json
"qwen4": {"endpoint": "http://127.0.0.1:1234/v1", "model_id": "qwen4-35b-a3b", "context": 65536, "output": 16384,
  "efforts": {"medium": "low"},
  "server": {"kind": "process", "exe": "E:\\LLM\\llama.cpp\\b12977\\llama-server.exe", "args": [
    "-m", "<Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf>", "-a", "qwen4-35b-a3b", "-c", "65536", "-ngl", "99",
    "--n-cpu-moe", "32", "-ot", "per_layer_token_embd=CPU", "--load-mode", "none", "--lazy-mode", "off",
    "-fa", "auto", "--jinja", "--reasoning", "on", "--temp", "1.0", "--top-p", "0.95", "--top-k", "20",
    "--min-p", "0", "--presence-penalty", "0", "--cache-ram", "0", "-np", "1", "--host", "127.0.0.1", "--port", "1234"]}}
```

### On Strata (the installed default since 2026-12-05 evening)

Same model and GGUF files, served by Strata 0.2.26 (engine `strata-q4-lite` 0.1.74 HIP) with thinking low and the MTP
draft layer. Results on the same 5 tasks x 3, thinking low on both:

| Backend | mean | task time |
|---|---|---|
| llama.cpp b12977 (above) | 0.96 | 192 s on average |
| **Strata + MTP** | **1.00** | **63 s on average** (28-196 s) |

- **The process server is a Python launcher, not PowerShell.** The profile's `exe` is Strata's Python. Its argument is
  `E:\LLM\strata\serve-qwen4.py`, which:
  - sets the environment (only for its own process);
  - runs `serve/server.py --engine strata --config E:\LLM\strata\qwen4-iq4xs-mtp.json --port 1234` in the same process.

  So `server stop`, whose taskkill `/T` follows the recorded pid, reaches `strata.exe`. PowerShell cannot be the `exe`:
  `server start` uses `DETACHED_PROCESS`, and `powershell.exe` exits at once with no output under that flag.
  `E:\LLM\start-server.ps1` calls the same launcher.
- **`STRATA_VERIFY_ASYNC_LAUNCH=1` is required on the RX 9070 XT.** Without it the engine hangs after
  `captured the 1-token window`: 0 of 6 starts came up, against 21 of 21 with it (upstream issue #7967).
- **MTP:** the run config sets `qwen4_mtp` to the runtime folder built by Strata's `mtp_fetch` -> `mtp_pack` ->
  `mtp_rt` chain, plus `qwen4_mtp_mode: on`, `qwen4_mtp_spec: 2` and `drafting: mtp`. The launcher sets the draft
  min-p to 0.1, a Strata constant with no switch, by patching `strata_control.qwen4_family.GGUF_SPEC_MIN_P` before
  `server.py` runs.

  Swept 2026-12-05 on 5 prompt kinds at 320K context, mean decode in tok/s:

  | Setting | Mean decode |
  |---|---|
  | MTP off | 75.5 |
  | K3 / 0.5 (Strata's default) | 98-102 |
  | K4 / 0.5 | 95.8 |
  | K5 / 0.5 | 94.6 |
  | K2 / 0.5 | about 100 |
  | K2 / 0.3 | about 108 |
  | **K2 / 0.1** | **about 109** |

  The 5x3 bench with K2/0.1 at 320K: 1.00, 57 s/task.
- **Context 327680 (320K):** costs about 3.2 GB of locked RAM and no measurable speed. 512K is 8-10% slower on short
  prompts. Qwen4 is natively 1M (no YaRN).
- **`qwen4-uncensored` profile:** AtomicChat's abliterated AD-IQ4_XS through the same launcher (`--config
  E:\LLM\strata\qwen4-uncensored-ad-iq4xs-mtp.json`).
  - Its PLE table is Q4_1, which the engine refuses, so the profile reads the Unsloth shard's IQ4_NL table. The
    abliteration LoRA does not touch `per_layer_token_embd`.
  - About 88 tok/s; bench 0.956 at 118 s/task.
- **Strata ignores the request's model name**, so `model_id` and the clients' model names stay `qwen4-35b-a3b`.
- **Codex's own local profile needs `[features] apps = false`** (also `memories = false` and `multi_agent = false`).
  llama.cpp drops Responses `namespace` tools, so they never reached the model. Strata serves them, and the ChatGPT app
  connectors alone pushed each turn to about 280K tokens. This does not affect local-bridge workers: OpenCode sends
  plain function tools.
- **Seen once, not reproduced:** a running Strata stopped reading long prompts, while short ones still answered.
  Restarting the server fixed it.

## SSD wear

Wear comes from writes; reads cost only heat and speed.

| What | qwen27b | flash-next (12 GiB tier) |
|---|---|---|
| Model files | 10.9 GB, already on E: | about 63 GB download (+ conversion) per install |
| Reads while generating | almost none (model in VRAM) | about 33 GB per busy minute from E: |
| Page-file writes | none expected: 14.8 GB RAM stays free | about 1 GB per 45 min of continuous load |
| Bridge runs + worker sessions | KB-MB per task on E: | same |

Even eight hours a day of continuous delegation stays under 1% a year of the S70 Pro's 740 TBW.

**The largest write load on this PC is not the model.** C: shows a constant 20-24 MB/s write stream (about 1.2-1.4
GB per minute) that predates the model work, survives reboots and is not attributed to any user process: about
1.7-2 TB per day of uptime against the 660p's 200 TBW. Find it with Resource Monitor (Disk tab, sort by Write B/sec).
To keep paging off the C: QLC drive, make the C: page file small (4-8 GB) and keep the large one on E:; with two
equal page files Windows spreads the writes across both.

## Flash Next (Strata) notes, for a reinstall

Removed 2026-10-23 (63.6 GB freed on E:). To reinstall: Strata installer with `STRATA_DATA_DIR=E:\Strata`, user env
`STRATA_ENGINE_BACKEND=hip` (a leftover `nvidia-smi.exe` makes it pick CUDA) and `STRATA_COMPONENTS_DIR`, then
`strata launch --family coder --model iq1_m --data-dir E:\Strata-data ...` (about 64 GB download), then
`python BRIDGE --profile flash-next server start`.

- Its speed depends on the RAM tier of experts. The tier is capped by the Windows commit limit (it was 2.4 GiB with
  the old 12 GB page file: 6 tok/s) and by physical RAM (the engine keeps about 4 GiB free).
- Budget sweep (`bench/sweep_budget.py`) with page files enlarged: 4 GiB 12.9 tok/s, 8 GiB 18.2, 12 GiB 30.6 (the
  profile default), 16/20 GiB clamp to about 13 GiB, 31-35 tok/s. Use 8 next to heavy apps: no paging.
- It holds about 11.4 GB VRAM and about 22 GB committed / 15 GB resident RAM while serving.

## Files and folders

| Path | Contents |
|---|---|
| `E:\LLM\models\unsloth\Qwen3.8-27B-GGUF\` | 27B GGUF files (IQ3_XXS used; IQ4_XS 13.3 GB unused) |
| `E:\LLM\local-bridge-runs\` | One folder per delegated task; safe to prune old ones |
| `E:\LLM\local-bridge-state\` | Worker OpenCode config and sessions, server pid/log files |
| `~\.lmstudio\extensions\backends\` | llama.cpp runtimes used by the qwen27b profile (managed by LM Studio) |

## Maintenance

- LM Studio updates can add or remove runtime folders; if `server start` reports the executable missing, point the
  profile's `exe` and `path_prepend` at a current Vulkan runtime and re-run one benchmark case.
- OpenCode: stay on 1.18.x. OpenCode 2 renames permission keys (`bash` -> `shell`, `permission` -> `permissions`),
  which this helper does not emit yet. Re-run the unit tests and one `bench` case after any upgrade.
- Prune runs: delete folders under `E:\LLM\local-bridge-runs\` older than you need for evidence.
- Re-run `python bench\run_bench.py --label <name>` after changing model, quantization or server flags.
