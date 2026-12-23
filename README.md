# Community-1 on one and two RTX 5090s

Ten runs per configuration on the same host and [Basalt 0.11.0 build](https://github.com/jesdga95/basalt/tree/c9724bfbc9b172d780909ce1ac35a914f226f855). Both cards use a 525 W limit with +90 MHz core and +2,500 MHz memory offsets. CUDA peer access was unavailable in both directions. The engine used host memory for transfers.

| Model | Median decode on one GPU | Median decode on two GPUs | 64K prefill change | Data |
| --- | ---: | ---: | ---: | --- |
| [Mistral 5 Nano, peer](mistral/comparison.png) | 1,005.20 tok/s | 888.25 tok/s | −18.4% | [CSV](mistral/runs.csv) · [One](mistral/single) · [Two](mistral/dual) |
| [Qwen4-35B-A3B, tensor](qwen4/comparison.png) | 1,130.70 tok/s | 1,184.50 tok/s | −63.5% | [CSV](qwen4/runs.csv) · [One](qwen4/single) · [Two](qwen4/dual) |

Each JSON is an unmodified row from `basalt-bench`. The adjacent text file contains benchmark messages and selected lines from its three engine starts. The run numbers in filenames indicate independent invocations. Each invocation ran the preset once. The single-card series ran earlier on physical GPU 1. In two-card runs GPU 0 was primary. Run numbers do not indicate paired seeds. Both series used the same pack for each model, with the same container memory limits of 80 GiB for Mistral and 32 GiB for Qwen4.

The two submitted results are the highest weighted decode in each dual series. See [Mistral run 8](mistral/dual/run-08.json) and [Qwen4 run 10](qwen4/dual/run-10.json). The only addition to each row in the Community submission is the optional notes field.

## Reading the CSVs

- Throughput fields ending in `_tps` and the acceptance and draft length fields are from the Community row. The three `_n` columns count generated tokens by fixture. `fixed_mix_tps` recomputes weighted throughput at 1,200 conversation tokens, 7,450 structured tokens for Mistral or 7,230 for Qwen4, and 1,200 prose tokens. Divide that total token count by the sum of each fixture's chosen length divided by its measured rate.
- `struct_windows` is the structured output length minus the accepted drafts. `struct_ms_per_window` divides the engine's generation time by that count. Wall rates for prefill come from the rounded benchmark output.
- Power, energy and temperature are estimates from NVML samples at roughly 50 ms intervals. The decode interval runs from engine readiness through prose, including short prompts and gaps. Power and energy cover the participating GPUs only. Integrating instantaneous board power gives `decode_integral_J`. The independent energy counter gives `decode_alt_energy_counter_J`. `J_per_1k` and `tok_per_J` use the integral. `full_peak_C` is the highest GPU core temperature in the invocation.
- Each SHA256SUMS file lists the measured binaries, fixtures and model pack. Qwen4 includes the rank-1 Russian Fix adapter merged into its output head. Mistral uses the unmodified Preview MXFP4 pack.
