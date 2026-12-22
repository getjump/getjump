### Pavel Savinov - Senior Backend Engineer (Go)

I build and run high-load backend systems in Go. Four years in production at Avito (classifieds, ~50M monthly users), Aviasales (flight search, ~15M) and Uzum (e-commerce logistics).

Based in Belgrade (CET). Open to remote roles, B2B contracts and relocation to the Netherlands or Germany.

[LinkedIn](https://www.linkedin.com/in/getjump) | [Blog](https://getjump.me) | [CV and experience](https://getjump.me/hire/) | getjump0@gmail.com

#### Selected work

- **Uzum:** took a parcel sorting service from product requirements to production at the first sorting center in 4 months. Wrote most of it: domain model, PostgreSQL schema, Kafka integration through a transactional outbox.
- **Aviasales:** freed ~1 GB of RAM per instance (~30%) across hundreds of instances by fixing memory leaks and retuning caches.
- **Aviasales:** moved badge logic from the iOS, Android and web clients to backend config. A badge change went from about a sprint plus app releases to a 30-minute config edit.
- **Avito:** owned SLOs, alerting and timeout fixes for 20+ promotion microservices: 99.9%+ availability at ~3.5k RPS.

**Stack:** Go, PostgreSQL, Kafka, Redis, Kubernetes, Docker, Prometheus, Grafana, Jaeger

#### Personal projects

| Project | What it is |
|---|---|
| [airbag](https://github.com/getjump/airbag) | Go. Sandbox for coding agents: the agent works in a copy-on-write branch of your workspace, and you review the result once. Early v0 |
| [tachyon](https://github.com/getjump/tachyon) | Rust. LLM inference engine and server for Apple Silicon, with a portable CPU backend. Research-grade |
| [llm-benches](https://github.com/getjump/llm-benches) | LLM benchmarks with real costs, published at [bench.getjump.me](https://bench.getjump.me) |
| [pr-review](https://github.com/getjump/pr-review) | Agent skill that reviews a pull request by running the old tests against the new code |
| [protondb-game-compatibility-prediction](https://github.com/getjump/protondb-game-compatibility-prediction) | Predicts Linux game compatibility from 350K+ community reports, 0.871 F1 ([write-up](https://getjump.me/posts/01-protondb-compatibility-ml-x-claude/)) |
| [ru-php-the-right-way](https://github.com/getjump/ru-php-the-right-way) | Russian translation of PHP: The Right Way, 390+ stars |

I use Claude Code and custom agent harnesses in daily work.
