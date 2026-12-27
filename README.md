# Heng (Kyo) Xu · Graduate AI Engineer, Sydney

I build developer tools for AI coding agents in Rust and deploy language models through Python APIs.

## Selected work

### [EntryPlug](https://github.com/Blacksun10282022/entryplug) · Shared project history for AI coding agents

I built a Rust CLI that lets Claude Code, Codex and Antigravity trace project decisions back to the original notes and conversations. Its MCP server exposes three read-only tools (`search`, `catchup`, `memory`).

- **Handoffs** · In a local test, each agent retrieved the expected answer and source ID from both other agents after the conversations synced (**6/6 handoffs**).
- **Retrieval** · Achieved **0.98 Recall@10** with SQLite FTS5 on a public benchmark of 50 synthetic queries in Chinese and English.
- **Governance and observability** · Added Git and client hooks to protect files and block recognised outbound commands such as `git push`. Exposed policy and search metrics via OpenTelemetry.

[Windows validation](https://github.com/Blacksun10282022/entryplug/blob/main/STATUS.md#local-validation-on-windows) · **256 Rust tests passed**. Two additional symlink scenarios passed separately with the required permissions.

### [AI-Powered PII Detection and Redaction Service](https://github.com/Blacksun10282022/AI-Powered-PII-Detection-and-Redaction-Service)

I led backend development and deployment for an eight-person University of Sydney capstone team (High Distinction). We delivered a FastAPI service that detects and masks personal information in text, DOCX, PDFs and images.

- Integrated PaddleOCR for scans, deployed Qwen via vLLM on the client's Linux GPU server (DGX Spark) and configured CI with Docker and GitHub Actions.
- On the original [holdout of 14,000 synthetic texts](https://github.com/Blacksun10282022/AI-Powered-PII-Detection-and-Redaction-Service/blob/main/docs/results/holdout_full_json_object.md), our LoRA-tuned student scored **0.9775 exact-span F1** against the teacher's 0.9505. The student's mean latency was 49% lower and its weighted over-redaction cost was 86% lower. The teacher retained higher recall for high-risk entities.

### [Luna](https://github.com/Blacksun10282022/Local-desktop-AI-companion-Luna) · Local desktop AI companion

Electron and FastAPI desktop assistant with Qwen2 models served by llama.cpp, dual-model routing, local/cloud fallback, startup orchestration and health checks.

## Stack

Python · Rust · SQL · FastAPI · Pydantic · pytest · PyTorch · LLMs / GenAI · RAG · MCP · vLLM · OpenTelemetry · PostgreSQL / pgvector · DuckDB · Docker · AWS · Terraform · GitHub Actions · Claude Code · Codex · Antigravity

## Contact

[LinkedIn](https://linkedin.com/in/heng-xu-557892320)
