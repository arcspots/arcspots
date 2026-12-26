<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img src="assets/banner-light.svg" alt="Alyson Ribeiro, AI infrastructure engineer, also working on EDR and the Windows kernel" width="100%">
</picture>

I'm an AI infrastructure engineer. I build the layer between an application and its language models: a gateway that keeps requests running when a model server fails, and a profiler that shows why inference is slow. I also build Sentinel Core, a security system for Windows.

**[AI infrastructure](#ai-infrastructure)** · **[More projects](#more-projects)** · **[Sentinel Core](#sentinel-core-from-edr-to-edr-hypervisor)** · **[Contact](#contact)**

## AI infrastructure

### [ARCSPOT AI Infrastructure](https://github.com/arcspots/arcspot-ai-infrastructure)

A gateway that sits in front of one or more model servers and decides whether, where and how safely each request runs. Applications use it through the same API as OpenAI. Python, FastAPI, Redis, Kubernetes.

<a href="https://github.com/arcspots/arcspot-ai-infrastructure#4-architecture">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/arcspots/arcspot-ai-infrastructure/main/docs/assets/arcspot-architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/arcspots/arcspot-ai-infrastructure/main/docs/assets/arcspot-architecture-light.svg">
  <img src="https://raw.githubusercontent.com/arcspots/arcspot-ai-infrastructure/main/docs/assets/arcspot-architecture-light.svg" alt="ARCSPOT architecture: clients call the gateway, which checks, admits and routes each request to a healthy model worker" width="100%">
</picture>
</a>

| Test | Result | Conditions |
|---|---|---|
| Losing a model server | **100 of 100** requests completed | Two `llama.cpp` workers: both running, one stopped, both back |
| Sustained requests | **900 of 900** completed | One worker, three concurrency levels |
| Detecting the failure | **7.18 s** | From stopping the worker to the first unhealthy report |
| Coming back | **3.63 s** | From restarting the worker to accepting requests |
| Rolling restart on Kubernetes | **0** failed requests | Both gateways replaced under load, with a simulated model |

Decisions behind it:

- **Never repeat an answer.** A request can move to another worker before its first word is sent, but not after. ([Failure behavior](https://github.com/arcspots/arcspot-ai-infrastructure#5-request-lifecycle-and-failure-behaviour))
- **Always give capacity back.** Each reservation is released exactly once, even if the client disconnects. ([ADR 0001](https://github.com/arcspots/arcspot-ai-infrastructure/blob/main/docs/adr/0001-leases-with-shielded-release.md))
- **Survive losing Redis.** Shared limits fall back to local ones instead of stopping the gateway. ([ADR 0004](https://github.com/arcspots/arcspot-ai-infrastructure/blob/main/docs/adr/0004-shared-client-limits-in-redis.md))
- **Test every change.** More than 1,500 tests run in CI, on Ubuntu and Windows.

[Code](https://github.com/arcspots/arcspot-ai-infrastructure) · [Engineering write-up](https://arcspots.github.io/arcspot-ai-infrastructure/) · [Raw benchmark data](https://github.com/arcspots/arcspot-ai-infrastructure/tree/main/benchmarks) · [Known limitations](https://github.com/arcspots/arcspot-ai-infrastructure#18-known-limitations)

### [ARCSPOT LLM Profiler](https://github.com/arcspots/arcspot-llm-profiler)

A C++17 command-line tool that finds what limits `llama.cpp` on a machine and tests whether a new setting or model file really made it faster.

<a href="https://github.com/arcspots/arcspot-llm-profiler">
<img src="https://raw.githubusercontent.com/arcspots/arcspot-llm-profiler/main/docs/timeline-split.svg" alt="Timeline of one model split between CPU and GPU, showing when each one computes and waits" width="100%">
</a>

**What it found on a GTX 1050:** the GPU looked slower than the CPU. The profiler showed the time going to the GPU, and the GPU was running at a reduced clock. At a stable clock, the result reversed.

| Generation speed | Reduced GPU clock | Stable GPU clock |
|---|---|---|
| CPU only | 40.2 tokens/s | 39.9 tokens/s |
| Everything on the GPU | 28.2 tokens/s | **64.3 tokens/s** |

- **Proof, not impressions.** It alternates the two configurations and reports the speedup with a 95% confidence interval.
- **A check for CI.** It can fail a build when a new setting or model file makes inference too slow. If the data is not enough to decide, it says so.
- **No changes to `llama.cpp`.** It records time through hooks and leaves the library as it is.

[Code](https://github.com/arcspots/arcspot-llm-profiler) · [Download for Windows or Linux](https://github.com/arcspots/arcspot-llm-profiler/releases/latest) · [Raw results](https://github.com/arcspots/arcspot-llm-profiler/tree/main/results)

## More projects

| Project | What it does | Built with |
|---|---|---|
| [FactoryPulse](https://github.com/arcspots/FactoryPulse) | Monitors simulated factory machines in real time ([video](https://youtu.be/sJ4BwxBfGrY)) | C#, .NET 9, SignalR, React |
| [FactoryMind AI](https://github.com/arcspots/FactoryMindAI) | Suggests machine maintenance steps and cites its sources, using a local LLM ([video](https://youtu.be/GnlZ2OLLkWU)) | Python, FastAPI, RAG, Ollama |
| [AtlasCore ERP](https://github.com/arcspots/atlascore-ERP) | ERP backend that keeps each company's data separate | Python, FastAPI, PostgreSQL |
| [LinkVault](https://github.com/arcspots/LinkVault) | Saves links, then tags and summarizes them with a local LLM | Node.js, React, Prisma, Ollama |

## Sentinel Core: from EDR to EDR hypervisor

Attackers can load a signed but vulnerable driver and use it to blind security tools from inside the kernel. Sentinel Core is my research EDR for Windows. The goal is an EDR that a hypervisor protects from that attack.

| Layer | What it does | Status |
|---|---|---|
| **Detection engine** (Python) | Watches processes, drivers and network connections, and explains each alert | Working |
| **Kernel driver** (C) | Will report processes, threads, loaded images and access to LSASS, where Windows keeps credentials | Early prototypes |
| **Hypervisor** (Intel VT-x/EPT) | Will run below Windows, protect the driver and detect tampering with the kernel | Planned |

What works today:

- **Live telemetry:** it reads process, driver and network events from Event Tracing for Windows (ETW).
- **Detection:** 26 rules mapped to MITRE ATT&CK, each with examples that must and must not trigger it.
- **Vulnerable drivers:** it checks the hash of each loaded driver against the LOLDrivers list, so renaming the file does not hide it.
- **Careful response:** it only monitors by default. When enforcement is on, it never acts on critical Windows processes.

The source is not public yet.

## Tools I use

**Languages:** Python, C, C++, C#, TypeScript, JavaScript\
**Backend:** FastAPI, ASP.NET Core, Node.js, PostgreSQL, SQL Server, Redis\
**AI:** llama.cpp, Ollama, RAG, embeddings\
**Windows internals:** Windows Driver Kit, ETW\
**Operations:** Docker, Kubernetes, GitHub Actions, Prometheus, Grafana

## Contact

[LinkedIn](https://www.linkedin.com/in/alyson-ribeiro-771578273/)
