# kea9997

Systems and local AI developer building custom CUDA/Rust inference engines, low-bit quantization kernels, and practical agent tooling.

---

### Flagship Project — [QALT](https://github.com/kea9997/QALT)

<p align="center">
  <a href="https://github.com/kea9997/QALT">
    <img src="https://raw.githubusercontent.com/kea9997/QALT/main/docs/qalt_release_card.png" width="100%" alt="QALT — Run 223 GB DeepSeek-V4.1-Flash-1214 on a single 24 GB laptop GPU">
  </a>
</p>

**[QALT](https://github.com/kea9997/QALT)** (`MIT`) is a standalone 3-tier (**VRAM + Pinned RAM + Parallel NVMe**) CUDA C++17 & Rust MoE inference engine:

- Runs **222.88 GB `DeepSeek-V4.1-Flash-1214`** (`IQ2_XXS-Engram-Q3_K`, 64K context) on a single 24 GB laptop GPU + 64 GB DDR5 + dual NVMe at **682.5 tok/s** 4K prefill and up to **58.05 tok/s** decode (3-tap MTP + Prompt Lookup, exact PPL `3.1491`, greedy parity PASS).
- Runs **Qwen3.8-Flash-Next** (`1,943.3 tok/s` prefill · up to `122.0 tok/s` decode, `0 B` SSD reads) and **Generic GGUF** (Llama / Qwen2–4 / Qwen3.5 Hybrid / MoE) in the same binary.
- Native **OpenAI** (`/v1/chat/completions`) and **Anthropic** (`/v1/messages`) APIs with parallel tool calling, **0 MiB** idle standby, and only **3 Python runtime deps** (`numpy`, `regex`, `jinja2` — no PyTorch required).

---

### Open-Source Projects

| Project | Stack | Focus |
|---|---|---|
| **[QALT](https://github.com/kea9997/QALT)** | `CUDA` `C++17` `Rust` | 3-tier local MoE inference engine with 3-tap MTP, native `Q3_K` Engram & dual API |
| **[codex-pocket](https://github.com/kea9997/codex-pocket)** | `JavaScript` `Android` | Windows + Android remote companion for Codex desktop sessions over Tailscale |
| **[factorybrain-autorag](https://github.com/kea9997/factorybrain-autorag)** | `JavaScript` | Manufacturing document binder, PO verification & MES/ERP AutoRAG system |
| **[ghelper-profile-lab](https://github.com/kea9997/ghelper-profile-lab)** | `JavaScript` `Windows` | Windows tray companion for saving, comparing & sharing G-Helper GPU/power profiles |
| **[qwen-status-tray](https://github.com/kea9997/qwen-status-tray)** | `C#` `Windows` | System tray telemetry dashboard and request queue for local Qwen servers |

---

### Primary Stack

`CUDA C++17` · `Rust` · `Python` · `TypeScript / JavaScript` · `C#` · `GGUF / Low-Bit Quantization` · `Speculative Decoding (MTP / EAGLE)`
