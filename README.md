<a href="https://othmanehousni.com">
  <picture>
    <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: reduce)" srcset="assets/lake-night.png">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/lake-day.png">
    <source media="(prefers-color-scheme: dark)" srcset="assets/lake-night.gif">
    <img src="assets/lake-day.gif" width="100%" alt="Othmane Housni, above a one-bit drawing of Lake Geneva and the Alps seen from Lausanne, with a red sun glittering on the water.">
  </picture>
</a>

I work on two floors of the stack. Downstairs: kernels, schedulers, caches, and a RISC-V CPU I wrote in Verilog. Upstairs: language models and agents, and everything it takes before people can rely on what they produce. In between, I ship full products, and I hunt bugs for sport in capture-the-flag competitions.

I’m doing an MSc in computer systems at EPFL, in Lausanne, and I’m looking for a **summer 2027 internship**. I think in French and Darija, work in English, and get by in Spanish.

[othmanehousni.com](https://othmanehousni.com) · [LinkedIn](https://www.linkedin.com/in/othmanehousni/) · [othmanehousni10@gmail.com](mailto:othmanehousni10@gmail.com)

### Where my hours go

- **Making LLM grading safe to rely on** at EPFL’s [Dependable Systems Lab](https://dslab.epfl.ch). Steve drafts feedback on about 6,120 pull requests and peer reviews an edition for a 170-student course, and is now spreading to other courses. The grade never comes from the model, and a coach always has the last word.
- **Teaching a model to read sign language** with the [EPFL AI Team](https://epflaiteam.ch). I own the data: four American Sign Language corpora, 1,645 hours of video, 133 keypoints a frame. Right now I’m building the stage that merges fingerspelled letters with the signing around them.
- **Running the IT** of the AI Team and of APML, EPFL’s Moroccan students’ association.
- **Teaching**: coaching Scrum teams through their Android apps, and helping run Responsible Software, a course on AI safety, fairness and explainability.

### The hard part

Every project has one problem that decides whether it works. These are mine.

| | |
| :-- | :-- |
| **Steve** | An LLM pipeline that a whole course depends on: atomic job claiming, retries, timeouts, rate limits, recovery from stale runs, and retrieval that a prompt injection can’t steer. |
| **NL2SQL** | The clauses every candidate query gets wrong together. My repair step keeps a regeneration only if it closes a gap it detected. BIRD Mini-Dev went from 51.8% to 63.2% (oracle bound 70.8%) with 49% fewer LLM calls and 47% lower P90 latency. [Report](https://othmanehousni.com/reports/chase-sql-contract-gap-regeneration.pdf) |
| **GESTURE** | Signing and fingerspelling mixed in one stream. Graph-convolutional and SkateFormer encoders, gated fusion, CTC, then Qwen3-8B for the English. |
| **A CPU scheduler** | Favouring short bursts of work, but only within bounds: a sched_ext policy in BPF with fixed-point load estimation and capacity-aware placement. |
| **Matrix multiply** | Knowing when to stop. 32× faster, until the limit was the memory bus and not the code. Same lab: a histogram that ran 11× slower on 8 threads, then 3.9× faster once false sharing was gone. |
| **DKVS** | Getting nodes to agree over plain UDP: consistent hashing, tunable R, W and N quorums, and a two-phase protocol for concurrent clients. |
| **Wikispeedia** | Why players one click away from the target still miss it, across 76,000 games on a graph of 4,604 Wikipedia articles. |
| **[GeoLausanne](https://github.com/othmanehousni/geolausanne)** | Lausanne and 15 nearby towns in voxels: a GitHub Actions pipeline turns swisstopo and OpenStreetMap data into 10,540 tiles streamed to the browser. |
| **[swiss](https://github.com/othmanehousni/swiss-cli)** | Nine official Swiss data APIs and the prices at eight grocery chains, one command each. |
| **[Sunbar](https://github.com/othmanehousni/Sunbar)** | Pushing a MacBook’s display past its usual brightness from the menu bar, with one filter inside WindowServer. |

### For the community

I built [Wasla](https://wasla.ch), a verified network for Moroccans in Switzerland, and [APML](https://apml.ch)’s site. I merged a display fix into [vorssaint-utils](https://github.com/vorssaint/vorssaint-utils/pulls?q=is%3Apr+author%3Aothmanehousni), a macOS toolkit with 33,600 stars. I also play crypto, pwn, reverse engineering and web challenges with [polygl0ts](https://polygl0ts.ch).

### Weekends, on a deadline

- **Best Product (CHF 5,000)** out of 900+ teams, START Hack Campus × Base: [STARS](https://github.com/elazdi-al/starthack-2025), event tickets on Base with Solidity contracts and EIP-712 signing.
- **2nd place**, START Hack Tour Etherlaken: [Radiant](https://github.com/elazdi-al/starthack-etherlacken), a health twin that never leaves the iPhone.
- **1st prize**, Junior Entreprise EPFL React Native Hackathon: NewIt, the news summarised by an LLM.
- **Finalist**, Battle of the Apps: [StudentConnect](https://github.com/StudentConnect-SwEnt/StudentConnect), an Android app built by a Scrum team of 7.

### Ask me about

- writing a CPU scheduler as a BPF program
- why text-to-SQL candidates fail together, and how to measure a fix honestly
- turning hours of video into something a model can learn from
- what has to be true before an LLM grades real students
- agents that do real work: tools, memory and an audit trail
- Swiss open data

### Toolbox

```
languages    C · Python · TypeScript · SQL · Kotlin · Java · Swift · Solidity
low level    RISC-V assembly · Verilog · Linux kernel · BPF and sched_ext
             OpenMP · pthreads · RCU · Verilator · CMake
models       PyTorch · Hugging Face · vLLM · Qwen · RTMPose · CTC
agents       Mastra · MCP · LangGraph · RAG · pgvector · Modal
evaluation   benchmarks · ablations · oracle bounds · cost and latency tracking
products     Next.js · React Native · Kotlin and Jetpack Compose
             Django · Supabase · PostgreSQL · Cloudflare Workers · three.js
shipping     Git · GitHub Actions · Docker · Playwright · Vitest · JUnit · Scrum
security     CTFs: crypto, pwn, reverse engineering, web
```

<sub>The lake follows your GitHub theme.</sub>
