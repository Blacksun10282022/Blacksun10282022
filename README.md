# Heng (Kyo) Xu

Graduate AI Engineer · Sydney, Australia · [LinkedIn](https://linkedin.com/in/heng-xu-557892320)

I build developer tools in Rust and document privacy APIs in Python.

## [EntryPlug](https://github.com/Blacksun10282022/entryplug) · Shared memory and safeguards for coding agents

I built a local Rust CLI and MCP server that lets developers resume work across Claude Code, Codex and Antigravity. They can trace decisions back to the original messages. Project hooks protect selected files and flag matching outbound commands for approval.

- **Cross-client handoffs** · After sync, each client retrieved the correct answer and source message ID from both other clients in a [local Windows test](https://github.com/Blacksun10282022/entryplug/blob/main/STATUS.md#local-validation-on-windows) (**6/6**).
- **Search** · The expected document appeared in the top 10 for **49 of 50** [English and Chinese queries](https://github.com/Blacksun10282022/entryplug/blob/main/bench/README.md) using SQLite FTS5.

## [PII Detection and Redaction](https://github.com/Blacksun10282022/AI-Powered-PII-Detection-and-Redaction-Service) · Document privacy

I led backend development and deployment for an eight-person University of Sydney capstone team (High Distinction). Our FastAPI service detects and masks personal information in text, PDFs, Word documents and scanned images.

On [14,000 synthetic texts](https://github.com/Blacksun10282022/AI-Powered-PII-Detection-and-Redaction-Service/blob/main/docs/results/holdout_full_json_object.md), our fine-tuned model achieved **0.9775 exact-span F1** with **49% lower mean latency** than the teacher. The teacher still caught a larger share of high-risk entities.

## [Luna](https://github.com/Blacksun10282022/Local-desktop-AI-companion-Luna) · Desktop AI assistant

Luna runs Qwen2 locally through llama.cpp. I connected an Electron interface to a FastAPI backend with model routing, startup health checks and optional cloud fallback.

**Tools** · Python, Rust, SQL, FastAPI, PyTorch, vLLM, MCP, OpenTelemetry, Docker and GitHub Actions.
