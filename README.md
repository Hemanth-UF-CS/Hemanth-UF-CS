# Hemanth Reddy

![Profile views](https://komarev.com/ghpvc/?username=Hemanth-UF-CS&label=Profile%20views&color=0e75b6&style=flat)

Software engineer at the University of Florida, working on data pipelines and ML systems. M.S. in Computer Science, University of Florida.

I build backend services, AI agents and ML systems, and I measure them: every number below comes from a benchmark or eval in the linked repo that you can rerun.

Portfolio: [hemanthufcs-beep.github.io](https://hemanthufcs-beep.github.io)

### Apps

| Project | What it is | Built with |
|---|---|---|
| [daily-intake-tracker](https://github.com/Hemanth-UF-CS/daily-intake-tracker) | A nutrition tracker that compares what you ate to daily limits. [Live](https://daily-intake-tracker.vercel.app) | React, TypeScript, Postgres |
| [hustler-console](https://github.com/Hemanth-UF-CS/hustler-console) | A study and job-search planner that works offline as a PWA, or multi-user with Supabase auth and row-level security. | React, TypeScript, Supabase |

### AI agents and developer tools

| Project | What it is | Built with |
|---|---|---|
| [VoiceCoder](https://github.com/Hemanth-UF-CS/VoiceCoder) | Voice-driven coding for VS Code. It turns speech into intents (write, refactor, test, commit) and applies reviewable diffs. A local grammar resolves 57% of the eval commands without a model call. | TypeScript, VS Code API, LLMs |
| [cf_ai_hostname_agent](https://github.com/Hemanth-UF-CS/cf_ai_hostname_agent) | An agent for Cloudflare for SaaS operators that onboards custom hostnames, explains failures from live DNS evidence, and removes them through durable workflows with human approval. [Live](https://cf-ai-hostname-agent.hemanthufcs.workers.dev) | TypeScript, Workers, Durable Objects, Workers AI |
| [multi-agent-orchestrator](https://github.com/Hemanth-UF-CS/multi-agent-orchestrator) | A planner that delegates to retriever, executor and verifier agents over shared typed state, with per-agent tracing, token accounting and a bounded replan loop. | Python, LangGraph |
| [react-agent](https://github.com/Hemanth-UF-CS/react-agent) | A ReAct loop written without a framework: validated tool calls, retry on bad arguments, a self-critique step, an AST-based calculator in place of `eval`, and a 30-task eval. | Python, Pydantic |
| [inbox-triage](https://github.com/Hemanth-UF-CS/inbox-triage) | Sorts a shared inbox and drafts replies for a person to review. It never sends mail, and the Gmail permission scope enforces that. | Python, Claude API, Gmail API |
| [Speak_Code](https://github.com/Hemanth-UF-CS/Speak_Code) | A Chrome extension for dictating code: spoken symbol names become code at the cursor in CodeMirror, Monaco, Ace and plain text fields. No API key or model calls. | JavaScript, Web Speech API |

### Backend and distributed systems

| Project | What it is | Built with |
|---|---|---|
| [feed-engine](https://github.com/Hemanth-UF-CS/feed-engine) | A social feed backend. Posts fan out through Kafka to per-user Redis sorted sets, consumers are idempotent so events can be replayed safely, and Postgres is the source of truth. CI starts the whole stack and checks that a post reaches a follower's feed. | Go, Kafka, Redis, PostgreSQL |
| [File-Transfer-System](https://github.com/Hemanth-UF-CS/File-Transfer-System) | Concurrent upload and download over TCP, one thread per client, with chunked I/O and path sanitisation. CI round-trips a 5 MB file byte for byte. | C++17, sockets |
| [BANKING-SYSTEMS](https://github.com/Hemanth-UF-CS/BANKING-SYSTEMS) | A multithreaded banking server with mutex-protected accounts and file-backed persistence. CI makes 1,000 concurrent deposits and checks the balance is exact. | C++17, sockets |
| [Quick_Chat](https://github.com/Hemanth-UF-CS/Quick_Chat) | Real-time chat that scales across server instances using Redis Pub/Sub, with message history served from Redis. Based on a published tutorial. | Go, WebSockets, Redis, React |

### ML systems

| Project | What it is | Built with |
|---|---|---|
| [nanoserve](https://github.com/Hemanth-UF-CS/nanoserve) | A GPT trained from scratch and the platform that serves it: KV cache, continuous batching, CUDA-graph decode, multi-LoRA routing, DPO, int8, and a gateway with failover and per-tenant cost tracking. 61.6k tokens/s on an RTX 4090. Killing a GPU server under load dropped 0 of 38,412 requests. | PyTorch, CUDA, FastAPI, Prometheus |
| [gpu-kernels-dl](https://github.com/Hemanth-UF-CS/gpu-kernels-dl) | Matmul, softmax and reduction kernels in Triton and CUDA C++, checked against PyTorch and a CPU reference. On an RTX 3090 the autotuned Triton matmul matches cuBLAS from N = 1024 up (69.3 vs 66.3 TFLOPS at 4096). | Triton, CUDA C++ |
| [llm-inference-runtime](https://github.com/Hemanth-UF-CS/llm-inference-runtime) | An inference runtime for Hugging Face models with a request scheduler, KV-cache pool and asyncio continuous batching. | Python, PyTorch, FastAPI |

### Trading systems and quant research

| Project | What it is | Built with |
|---|---|---|
| [TitanExchange](https://github.com/Hemanth-UF-CS/TitanExchange) | An exchange simulator and NASDAQ ITCH 5.0 book rebuilder: deterministic price-time matching, an allocation-free order book checked event by event against a `std::map` oracle, journaled crash recovery, and a wait-free SPSC ring. Rebuilds real ITCH at 33.2M messages/s against 10.4M for the baseline. | C++20 |
| [AlphaForge](https://github.com/Hemanth-UF-CS/AlphaForge) | A research engine asking whether order-book signals survive latency and costs. Order flow predicts 1 s moves (IC 0.36), two thirds of that is gone at 100 ms, and no policy was profitable after costs. The test day was evaluated once. | Python, C++, PyTorch |

### Security

| Project | What it is | Built with |
|---|---|---|
| [agent-shield](https://github.com/Hemanth-UF-CS/agent-shield) | A security gateway for AI agents: prompt-injection detection, streaming secret and PII redaction, per-tenant MCP tool authorization, fail-closed by default. On 8,065 held-out samples it scores F1 0.952 at a 0.69% false-positive rate, adding 19 to 36 ms at p95. | Go, PyTorch, PostgreSQL RLS, React |
| [threat-stream](https://github.com/Hemanth-UF-CS/threat-stream) | A threat detection pipeline: Kafka into Go workers running Sigma rules, sliding-window correlation and anomaly models, with ClickHouse storage. About 10k events/s on one laptop, p95 detection 37 to 56 ms, 18 of 18 attack scenarios caught, and zero acknowledged events lost when a worker and a sink are killed mid-stream. | Go, Kafka, ClickHouse, Redis |
