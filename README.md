<a href="https://othmanehousni.com">
  <picture>
    <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: reduce)" srcset="assets/lake-night.png">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/lake-day.png">
    <source media="(prefers-color-scheme: dark)" srcset="assets/lake-night.gif">
    <img src="assets/lake-day.gif" width="100%" alt="Othmane Housni, above a one-bit drawing of Lake Geneva and the Alps seen from Lausanne, with a red sun glittering on the water.">
  </picture>
</a>

I work on two floors of the stack. Downstairs: kernels, schedulers, caches, and a RISC-V CPU I wrote in Verilog. Upstairs: language models and agents, and everything it takes before people can rely on what they produce. In between, I ship full products, and once, a Wii.

I’m doing an MSc in computer systems at EPFL, in Lausanne, and I’m looking for a **summer 2027 internship**. I think in French and Darija, work in English, and get by in Spanish.

[othmanehousni.com](https://othmanehousni.com) · [LinkedIn](https://www.linkedin.com/in/othmanehousni/) · [othmanehousni10@gmail.com](mailto:othmanehousni10@gmail.com)

### Right now

- Software engineering intern at EPFL’s [Dependable Systems Lab](https://dslab.epfl.ch), on Steve.
- Machine learning engineer on GESTURE, at the [EPFL AI Team](https://epflaiteam.ch).
- Head of IT for the AI Team and for APML, EPFL’s Moroccan students’ association.
- Teaching assistant: Scrum coaching in The Software Enterprise, and Responsible Software, a course on AI safety, fairness and explainability.

### Main projects

**Steve** · private · Next.js, Supabase, Deno\
LLM grading for EPFL’s software engineering course: feedback drafts on about 6,120 pull requests and peer reviews an edition, for 170 students, now spreading to other courses. I made the pipeline production-ready: atomic job claiming, retries, timeouts, rate limits, recovery from stale runs, and retrieval that a prompt injection can’t steer. The model writes the feedback. It never picks the grade, and a coach always has the last word.

**GESTURE** · EPFL AI Team · PyTorch, RTMPose, Qwen3-8B\
American Sign Language video in, English out, with a team of 7. I own the data: four corpora, 1,645 hours, 133 keypoints a frame, split into signing and fingerspelling. The model is graph-convolutional and SkateFormer encoders, gated fusion and CTC, with Qwen3-8B writing the sentence. Right now I’m building the stage that merges spelled letters with the signs around them.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/wave-dark.gif"><img src="assets/wave-light.gif" width="60%" alt="A dotted pose skeleton waving one red hand. Hours of sign language watched: RTMPose 1,645, me fewer."></picture></p>

**[Sunbar](https://github.com/othmanehousni/Sunbar)** · Swift 6\
My MacBook Pro goes brighter than macOS lets it, from the menu bar. One floating-point filter applies the gain inside WindowServer, and a single HDR pixel convinces the panel to stay in its bright mode. The boost follows you across Spaces and Mission Control.

**[swiss](https://github.com/othmanehousni/swiss-cli)** · TypeScript\
Switzerland in the terminal: nine official data APIs and the prices at eight grocery chains, one command each. Trains, health insurance premiums, and the question that matters: `swiss aare` says the Aare in Bern is 13.2 °C. Not today, then.

**[GeoLausanne](https://github.com/othmanehousni/geolausanne)** · three.js, Supabase, Cloudflare\
Lausanne and 15 nearby towns rebuilt in voxels. A GitHub Actions pipeline turns swisstopo and OpenStreetMap data into 10,540 tiles streamed to your browser, and the community marks where the halal food is, which is the important layer.

**Wii** · private · Next.js, three.js, Web Audio\
A portfolio you play. A Wii-style menu on a TV floating in a quiet 3D room, where every channel is a piece of my work and twelve are original mini-games: bowling, archery, fishing for Lake Geneva’s perch. My Mii walks around the room, cheers your strikes, sulks at your gutter balls and falls asleep after 40 seconds of quiet. Every sound is synthesised; there isn’t a single audio file.

### Four labs inside Linux

For Advanced Operating Systems I built and booted my own kernel, then kept going deeper. The code stays private, as EPFL asks.

- **A system call.** Number 472, `advos_shift`, Caesar-shifts a buffer from userspace in place. Linux now does ROT13.
- **An RCU hash table with sequence locks.** Readers never take a lock, so a reader can be holding a node while a writer moves it to another bucket, then report with total confidence that your key doesn’t exist. Bucket-specific end markers and sequence counters catch it, and a litmus test run with herd7 under the Linux kernel memory model shows a torn read can never be accepted.
- **A CPU scheduler** as a sched_ext policy in BPF: fixed-point load estimation, bounded discounts for short bursts, weighted virtual time and capacity-aware placement.
- **A demand pager with a frame budget:** page faults, dirty tracking, sampling, prefetching, and four replacement policies (FIFO, LRU, CLOCK, and Linux’s two lists, which forget the pages you read once before the ones you read twice; relatable). FIFO is the one that gets worse when you give it more memory.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/syscall-dark.gif"><img src="assets/syscall-light.gif" width="49%" alt="A terminal calls advos_shift on Hello, Linux! with key 13, and the letters roll into Uryyb, Yvahk!"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="assets/belady-dark.gif"><img src="assets/belady-light.gif" width="49%" alt="FIFO page replacement on the same accesses: 9 faults with 3 frames, 10 faults with 4. More memory, more faults."></picture>

### The rest

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/wall-dark.gif"><img src="assets/wall-light.gif" width="60%" alt="A bar grows from 1x to 9x to 32x and keeps bumping into a dithered wall labelled memory bandwidth."></picture></p>

| | |
| :-- | :-- |
| **Matrix multiply** | 32× faster, from 0.357 s to 0.011 s, until the limit was the memory bus and not the code. Same lab: a histogram that ran 11× slower on 8 threads, then 3.9× faster once false sharing was gone. |
| **NL2SQL** | CHASE-SQL rebuilt on open Qwen models at EPFL’s DIAS Lab. My repair step keeps a regeneration only if it closes a gap it detected: BIRD Mini-Dev from 51.8% to 63.2% (oracle bound 70.8%), with 49% fewer LLM calls and 47% lower P90 latency. [Report](https://othmanehousni.com/reports/chase-sql-contract-gap-regeneration.pdf) |
| **DKVS** | A key-value store over plain UDP: consistent hashing, tunable R, W and N quorums, and a two-phase protocol for concurrent clients. |
| **RISC-V CPU** | Interrupts and CSR instructions in about 1,300 lines of Verilog, plus Game of Life in RISC-V assembly. |
| **Wikispeedia** | Why players one click away from the target still miss it, across 76,000 games on a graph of 4,604 Wikipedia articles. |
| **[Wasla](https://wasla.ch)** | A verified, members-only network for Moroccans in Switzerland. |
| **[APML](https://apml.ch)** | The site of EPFL’s Moroccan students, drawn from generative zellige. |
| **Callout** | Comment threads and live cursors pinned to a 3D model, shared with AI agents over MCP. |
| **Mascott** | A text prompt to a rigged, animated 3D mascot. I own rigging, motion generation and retargeting. |
| **Procora** | A procurement agent that finds suppliers, runs a four-step request for quotes and keeps an audit trail. |
| **[AskEd](https://github.com/othmanehousni/AskEd)** | Answers from EdStem course forums, with a browser extension that picks up your session. |

I also merged a display fix into [vorssaint-utils](https://github.com/vorssaint/vorssaint-utils/pulls?q=is%3Apr+author%3Aothmanehousni), a macOS toolkit with 33,600 stars.

### Hackathons

- **Winner of the Nexthink track and 3rd overall**, LauzHack 2026: [Molière](https://github.com/othmanehousni/lauzhack-2026), a mole in round spectacles that listens to your call and puts the right slide on the screen you share. When you can’t talk, its mime mode reads your lips and says the sentence aloud in your own cloned voice.
- **Best Product (CHF 5,000)** out of 900+ teams, START Hack Campus × Base 2025: [STARS](https://github.com/elazdi-al/starthack-2025), event tickets on Base with Solidity contracts and EIP-712 signing.
- **2nd place**, START Hack Tour Etherlaken 2026: [Radiant](https://github.com/elazdi-al/starthack-etherlacken), a health twin that never leaves the iPhone.
- **1st prize**, Junior Entreprise EPFL React Native Hackathon 2025: NewIt, the news summarised by an LLM.
- **Finalist**, Battle of the Apps 2025: [StudentConnect](https://github.com/StudentConnect-SwEnt/StudentConnect), an Android app built by a Scrum team of 7.

### Ask me about

- writing a CPU scheduler as a BPF program
- why a lock-free reader can be confidently wrong, and how to prove it can’t be
- why text-to-SQL candidates fail together, and how to measure a fix honestly
- what has to be true before an LLM grades real students
- the Aare’s temperature, at any time

### Toolbox

```
languages    C · Python · TypeScript · SQL · Kotlin · Java · Swift · Solidity
low level    RISC-V assembly · Verilog · Linux kernel · BPF and sched_ext
             RCU · OpenMP · pthreads · herd7 and LKMM · Verilator · CMake
models       PyTorch · Hugging Face · vLLM · Qwen · RTMPose · CTC
agents       Mastra · MCP · LangGraph · RAG · pgvector · Modal
evaluation   benchmarks · ablations · oracle bounds · cost and latency tracking
products     Next.js · React Native · Expo · Jetpack Compose
             Django · Supabase · PostgreSQL · Cloudflare Workers · three.js
shipping     Git · GitHub Actions · Docker · Playwright · Vitest · JUnit · Scrum
```

<sub>The lake follows your GitHub theme.</sub>
