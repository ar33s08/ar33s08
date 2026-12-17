# Arees Manesia

I build AI agent tooling, verification harnesses, and local LLM infrastructure.

### Agent runtimes and observability

| Repo | What it does |
| --- | --- |
| [agent-forge](https://github.com/ar33s08/agent-forge) | Small runtime for AI agents: checks tool inputs before they run, caps steps and spend, records a trace of every run. |
| [agent-blackbox](https://github.com/ar33s08/agent-blackbox) | Flight recorder and detection/response for AI agents: MCP stdio proxy, hash-chained logs. |
| [goldfish](https://github.com/ar33s08/goldfish) | Measure what your agent forgets: inject canaries, grow the session, check what survived. |
| [contextfloor](https://github.com/ar33s08/contextfloor) | Measure what your agent loads before you type a word. |
| [cagematch](https://github.com/ar33s08/cagematch) | Run the same agent task suite across providers, models, and harness policies with replay-verified scores. |
| [scentline](https://github.com/ar33s08/scentline) | Stigmergic trail memory for web agents. |

### LLM inference on a single DGX Spark

| Repo | What it does |
| --- | --- |
| [certus](https://github.com/ar33s08/certus) | CUDA-graph-pinned LLM inference engine for NVIDIA GB10 (DGX Spark). |
| [siliconref](https://github.com/ar33s08/siliconref) | Independent referee for LLM inference stacks: hash-pinned probe matrix. |
| [parity](https://github.com/ar33s08/parity) | Replays prompts against a cloud model and a local one, issues a hash-pinned equivalence certificate. |
| [gguf-sentinel](https://github.com/ar33s08/gguf-sentinel) | GGUF (llama.cpp) model-file validator: 17 semantic rules. |
| [nemotron-spark-tune](https://github.com/ar33s08/nemotron-spark-tune) | Tuning Nemotron 3.5 Super VL on a single DGX Spark. |

### Security and verification

| Repo | What it does |
| --- | --- |
| [crossfire](https://github.com/ar33s08/crossfire) | Independent referee for agentic security tools. |
| [llm-canary](https://github.com/ar33s08/llm-canary) | Canary-credential honeypot for AI-agent API-key theft. |
| [feature-heist](https://github.com/ar33s08/feature-heist) | Teardowns of paid app features and clean-room rebuilds. |

### Apps and data

| Repo | What it does |
| --- | --- |
| [oc-bfterv](https://github.com/ar33s08/oc-bfterv) | AI offensive coordinator for 7v7 flag football. Runs offline on any phone. |
| [ediscovery-copilot](https://github.com/ar33s08/ediscovery-copilot) | Citation-grounded document review copilot. |
| [clerk](https://github.com/ar33s08/clerk) | Cited legal evidence retrieval kit. |
| [proofquery](https://github.com/ar33s08/proofquery) | Governed DuckDB warehouse over real data with an evidence-locked analyst interface. |
| [nemodeck](https://github.com/ar33s08/nemodeck) | Operator console for NemoClaw sandboxes. |
| [aws-cloud-ops](https://github.com/ar33s08/aws-cloud-ops) | AWS Cloud Ops toolkit for EOL/EOS remediation. |
