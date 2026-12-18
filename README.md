# Heng (Kyo) Xu · Graduate AI Engineer, Sydney

I build Python and Rust tooling around language models: agent workflows, retrieval, model evaluation and serving, observability, and the guardrails that keep AI coding agents inside the rules they were given.

## Selected work

### EntryPlug: governance and observability for AI coding agents
**Public · Rust** · [github.com/Blacksun10282022/entryplug](https://github.com/Blacksun10282022/entryplug)

A single-binary Rust CLI and read-only MCP server (3.15 MiB, zero runtime dependencies) that lets AI coding agents (Claude Code, Codex and Antigravity) work from one person's written rules and notes, while keeping them from editing protected files or running outbound writes unasked.

- **Protected files & outbound gates enforced in code, not prompts:** a unified `PreToolUse` worktree lock, Claude Code deny rules, and a Git `pre-commit` hook enforce write boundaries (`git push`, `gh`, HTTP POST, mail and publish tools blocked), verified live across Claude Code, Codex and Antigravity.
- **Read-only MCP retrieval:** dependency-free SQLite FTS5 search (Chinese and English) with **0.98 Recall@10** on a public 50-case gold set, backed by **25/25** Rust integration and ratchet tests (`cargo test --offline`).
- **Agent observability:** rotating local session telemetry and `plug review --otel` (OpenTelemetry OTLP/JSON export) tracking policy block rates, search latency (<10ms median overhead), and citation grounding across 3 AI clients.

### AI-Powered PII Detection and Redaction Service: USYD capstone (High Distinction)
**Public portfolio edition · Python** · [github.com/Blacksun10282022/AI-Powered-PII-Detection-and-Redaction-Service](https://github.com/Blacksun10282022/AI-Powered-PII-Detection-and-Redaction-Service)

An 8-person, client-delivered project; I led backend and deployment.

- FastAPI service for text, DOCX, PDF and images (PaddleOCR), with versioned masking policies and structured entity spans.
- Fine-tuned LoRA student model served via vLLM on the client's Linux GPU server: **F1 0.9775** against the teacher's **0.9505** on a 14,000-row holdout, halving inference latency and cutting over-redaction 7x.
- Docker and GitHub Actions CI; client deployment validated on an on-prem Linux GPU server (DGX Spark) with OpenAPI contract and operations handover.

### Luna: local desktop AI companion
[github.com/Blacksun10282022/Local-desktop-AI-companion-Luna](https://github.com/Blacksun10282022/Local-desktop-AI-companion-Luna)

Electron + FastAPI desktop assistant with llama.cpp-served Qwen2 models, dual-model routing, local/cloud fallback, startup orchestration and health checks.

## Stack

Python · Rust · SQL · FastAPI · Pydantic · pytest · PyTorch · LLMs / GenAI · RAG · MCP · vLLM · OpenTelemetry · PostgreSQL / pgvector · DuckDB · Docker · AWS · Terraform · GitHub Actions · Claude Code · Codex · Antigravity

## Contact

[LinkedIn](https://linkedin.com/in/heng-xu-557892320)
