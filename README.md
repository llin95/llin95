# B70 Field Notes

Practical notes from running local LLM inference on an Intel Arc Pro B70 32 GB system.

| Guide | Scope | Current takeaway |
| [Intel Arc Pro B70 + B-Line (Xenithium) setup](https://github.com/llin95/-Intel-Arc-Pro-B70-llama.cpp-SYCL-Setup/blob/main/qwen4-bline-b70.md) | B-Line SYCL/ESIMD AOT builds, isolated NEO 26.44 runtime, Qwen4-35B-A3B 4-bit serving, DBlaze-FT drafting | Current preferred Qwen4 path uses B-Line v1.0.0, int8-v4 KV, 1M context, 16 slots, RESERVE=1.6, and the DBlaze-FT drafter. |
|---|---|---|
| [Intel Arc Pro B70 + llama.cpp SYCL setup](https://github.com/llin95/-Intel-Arc-Pro-B70-llama.cpp-SYCL-Setup) | llama.cpp SYCL builds, runtime environment, GGUF serving, release checks | Best validated Qwen3.6 GGUF path uses f16 KV, flash attention, `--parallel 1`, `-b 8192`, `-ub 4096`. |
| [Intel Arc Pro B70 + vLLM XPU + Qwen3.8-27B](https://github.com/llin95/-Intel-Arc-Pro-B70-llama.cpp-SYCL-Setup/blob/main/qwen38-vllm-xpu-b70.md) | vLLM XPU Docker serving, Qwen3.8 GPTQ INT4, FP8 KV, MTP4 | Current preferred Qwen3.8 path uses vLLM v0.30, `float16`, FP8 KV, MTP4, 180K context, and medium reasoning defaults. |

## Current Focus

- B-Line (Xenithium fork) Qwen4-35B-A3B serving on one B70 over TB3 eGPU

- Intel Arc Pro B70 / Battlemage / Xe2 inference tuning
- llama.cpp SYCL release tracking and long-context validation
- vLLM XPU Docker serving for Qwen-class models
- Practical measurements from real local agent workloads

## Useful Commands

```bash
# vLLM health and model list
curl http://127.0.0.1:11444/health
curl http://127.0.0.1:11444/v1/models

# vLLM metrics
curl -s http://127.0.0.1:11444/metrics | grep -E 'vllm:(prompt_tokens_total|generation_tokens_total|time_to_first_token_seconds_sum|e2e_request_latency_seconds_sum|spec_decode_num_draft_tokens_total|spec_decode_num_accepted_tokens_total|kv_cache_usage_perc)'

# B70 memory and power
xpu-smi --query-gpu=memory.used,memory.total,memory.free,utilization.memory,power.draw --id=0 --format=csv
```
