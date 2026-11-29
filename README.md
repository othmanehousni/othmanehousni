<a href="https://othmanehousni.com">
  <picture>
    <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: reduce)" srcset="assets/lake-night.png">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/lake-day.png">
    <source media="(prefers-color-scheme: dark)" srcset="assets/lake-night.gif">
    <img src="assets/lake-day.gif" width="100%" alt="Othmane Housni, above a one-bit drawing of Lake Geneva and the Alps seen from Lausanne, with a red sun glittering on the water.">
  </picture>
</a>

I’m a full-stack engineer: I build products end to end. On the back, Postgres schemas with row-level security, APIs, job queues and the workers behind them. On the front, interfaces with real motion in them, on the web, on phones and on the Mac. In the middle, more and more, the LLM pipelines and agents that hold it together. And when something is slow or strange, I go down to the kernel to find out why. So far that has given grading platforms, community networks, a city in voxels and, once, a Wii.

Day to day: **TypeScript, Python, SQL, Kotlin, Swift and C**. **Next.js, React, TanStack Start, React Native, Jetpack Compose, SwiftUI, Tailwind and three.js** on the front. **Node.js, Django, Supabase, PostgreSQL, pgvector, Firebase and Cloudflare Workers** on the back. **PyTorch, vLLM, Mastra and MCP** for the models.

I’m doing an MSc in computer systems at EPFL, in Lausanne, and I’m looking for a **summer 2027 internship**. I think in French and Darija, work in English, and get by in Spanish.

[othmanehousni.com](https://othmanehousni.com) · [LinkedIn](https://www.linkedin.com/in/othmanehousni/) · [othmanehousni10@gmail.com](mailto:othmanehousni10@gmail.com)

### Right now

- Software engineering intern at EPFL’s [Dependable Systems Lab](https://dslab.epfl.ch), on Steve.
- Machine learning engineer on GESTURE, at the [EPFL AI Team](https://epflaiteam.ch).
- Head of IT for the AI Team and for APML, EPFL’s Moroccan students’ association.
- Teaching assistant: Scrum coaching in The Software Enterprise, and Responsible Software, a course on AI safety, fairness and explainability.

### Main projects

<table>
  <tr>
    <td width="42%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/steve-dark.gif"><img src="assets/steve-light.gif" width="100%" alt="Steve's pipeline: merge, snapshot, judge, verify, score, publish. An LLM tag tries to reach the score row and is told no. The model writes, it never grades."></picture></td>
    <td valign="top"><b>Steve</b> · private · Next.js, Supabase, Deno<br><br>LLM grading for EPFL’s software engineering course: feedback drafts on about 6,120 pull requests and peer reviews an edition, for 170 students, now spreading to other courses. I made the pipeline production-ready: atomic job claiming, retries, timeouts, rate limits, recovery from stale runs, and retrieval that a prompt injection can’t steer. The model writes the feedback. It never picks the grade.</td>
  </tr>
  <tr>
    <td width="42%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/gesture-dark.gif"><img src="assets/gesture-light.gif" width="100%" alt="A dotted pose skeleton waving one red hand. Hours of sign language watched: RTMPose 1,645, me fewer."></picture></td>
    <td valign="top"><b>GESTURE</b> · EPFL AI Team · PyTorch, RTMPose, Qwen3-8B<br><br>American Sign Language video in, English out, with a team of 7. I own the data: four corpora, 1,645 hours, 133 keypoints a frame, split into signing and fingerspelling. Graph-convolutional and SkateFormer encoders, gated fusion and CTC, then Qwen3-8B writes the sentence. Right now I’m merging spelled letters with the signs around them.</td>
  </tr>
  <tr>
    <td width="42%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/sunbar-dark.gif"><img src="assets/sunbar-light.gif" width="100%" alt="A brightness slider stops at a mark labelled macOS stops here, then keeps going in red while the screen gets brighter. Sunbar doesn't."></picture></td>
    <td valign="top"><b><a href="https://github.com/othmanehousni/Sunbar">Sunbar</a></b> · Swift 6, SwiftUI<br><br>My MacBook Pro goes brighter than macOS lets it, from the menu bar. One floating-point filter applies the gain inside WindowServer, and a single HDR pixel convinces the panel to stay in its bright mode. The boost follows you across Spaces and Mission Control.</td>
  </tr>
  <tr>
    <td width="42%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/swiss-dark.gif"><img src="assets/swiss-light.gif" width="100%" alt="A terminal runs swiss aare: the Aare in Bern is 13.2 degrees. A thermometer settles low. Swim? Not today."></picture></td>
    <td valign="top"><b><a href="https://github.com/othmanehousni/swiss-cli">swiss</a></b> · TypeScript, Node.js, Zod<br><br>Switzerland in the terminal: nine official data APIs and the prices at eight grocery chains, one command each. Trains, health insurance premiums, and the question that matters: is the Aare warm enough to swim in?</td>
  </tr>
  <tr>
    <td width="42%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/geolausanne-dark.gif"><img src="assets/geolausanne-light.gif" width="100%" alt="Voxel blocks rise into a small city while a tile counter climbs to 10,540, then a red pin drops on the tallest block: halal food, the important layer."></picture></td>
    <td valign="top"><b><a href="https://github.com/othmanehousni/geolausanne">GeoLausanne</a></b> · TypeScript, three.js, Supabase, Cloudflare<br><br>Lausanne and 15 nearby towns rebuilt in voxels. A GitHub Actions pipeline turns swisstopo and OpenStreetMap data into 10,540 tiles streamed to your browser, and the community marks where the halal food is.</td>
  </tr>
  <tr>
    <td width="42%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/wii-dark.gif"><img src="assets/wii-light.gif" width="100%" alt="A stick figure watches a TV while an idle timer counts to 40 seconds, then lies down and falls asleep."></picture></td>
    <td valign="top"><b>Wii</b> · private · Next.js, three.js, Web Audio<br><br>A portfolio you play. A Wii-style menu on a TV floating in a quiet 3D room, where every channel is a piece of my work and twelve are original mini-games: bowling, archery, fishing for Lake Geneva’s perch. My Mii walks around, cheers your strikes, sulks at your gutter balls and falls asleep after 40 seconds of quiet. Every sound is synthesised; there isn’t a single audio file.</td>
  </tr>
  <tr>
    <td colspan="2"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/wii-menu-dark.gif"><img src="assets/wii-menu-light.gif" width="100%" alt="A pointer picks Strike Lane from a grid of channels. On the lane, the ball hooks into the gutter and all ten pins stay up. Gutter ball: my Mii takes it personally, and the figure beside the lane hangs its head."></picture></td>
  </tr>
  <tr>
    <td width="42%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/callout-dark.gif"><img src="assets/callout-light.gif" width="100%" alt="A wireframe cube turns with a red comment pinned to one corner. An agent's cursor follows it and asks: this corner again?"></picture></td>
    <td valign="top"><b>Callout</b> · TanStack Start, React Three Fiber, Cloudflare Durable Objects<br><br>Real-time 3D annotation: comment threads and live cursors anchored to a model’s geometry, synced through Durable Objects and shared with AI agents over MCP, so an AI agent reads the same threads you do.</td>
  </tr>
  <tr>
    <td width="42%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/mascott-dark.gif"><img src="assets/mascott-light.gif" width="100%" alt="A prompt types: a croissant that dances. A croissant appears, gets red rig joints and legs, and starts bouncing. Rigged, animated, thrilled."></picture></td>
    <td valign="top"><b>Mascott</b> · Mastra, Modal, Blender<br><br>A text prompt to a rigged, animated 3D mascot, with a teammate. Mastra agents run Python GPU jobs on Modal; I own the animation: rigging (UniRig, Puppeteer), motion generation (NVIDIA Kimodo) and retargeting. The croissant is my drawing. Mascott does better.</td>
  </tr>
  <tr>
    <td width="42%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/apml-dark.gif"><img src="assets/apml-light.gif" width="100%" alt="Eight-pointed zellige stars appear row by row in red and ink. Zellige, but it's a for loop."></picture></td>
    <td valign="top"><b><a href="https://apml.ch">APML</a></b> · Next.js 16, three.js, Base UI<br><br>The site of EPFL’s Moroccan students’ association, which I run the IT for. Generative zellige, a 3D doorway you scroll through, and every page in French and English.</td>
  </tr>
</table>

### Four labs inside Linux

For Advanced Operating Systems I built and booted my own kernel, then kept going deeper. The code stays private, as EPFL asks.

- **A system call.** Number 472, `advos_shift`, Caesar-shifts a buffer from userspace in place. Linux now does ROT13.
- **An RCU hash table with sequence locks.** Readers never take a lock, so a reader can be holding a node while a writer moves it to another bucket, then report with total confidence that your key doesn’t exist. Bucket-specific end markers and sequence counters catch it, and a litmus test run with herd7 under the Linux kernel memory model shows a torn read can never be accepted.
- **A CPU scheduler** as a sched_ext policy in BPF: fixed-point load estimation, bounded discounts for short bursts, weighted virtual time and capacity-aware placement.
- **A demand pager with a frame budget:** page faults, dirty tracking, sampling, prefetching, and four replacement policies (FIFO, LRU, CLOCK, and Linux’s two lists, which forget the pages you read once before the ones you read twice; relatable). FIFO is the one that gets worse when you give it more memory.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/syscall-dark.gif"><img src="assets/syscall-light.gif" width="49%" alt="A terminal calls advos_shift on Hello, Linux! with key 13, and the letters roll into Uryyb, Yvahk!"></picture> <picture><source media="(prefers-color-scheme: dark)" srcset="assets/belady-dark.gif"><img src="assets/belady-light.gif" width="49%" alt="FIFO page replacement on the same accesses: 9 faults with 3 frames, 10 faults with 4. More memory, more faults."></picture>

### More projects

| | |
| :-- | :-- |
| **NL2SQL** | CHASE-SQL rebuilt on open Qwen models at EPFL’s DIAS Lab. My repair step keeps a regeneration only if it closes a gap it detected: BIRD Mini-Dev from 51.8% to 63.2% (oracle bound 70.8%), with 49% fewer LLM calls and 47% lower P90 latency. [Report](https://othmanehousni.com/reports/chase-sql-contract-gap-regeneration.pdf) |
| **[AskEd](https://github.com/othmanehousni/AskEd)** | Answers from EdStem course forums, retrieved from Upstash Vector, with a browser extension that picks up your session. |
| **[Wasla](https://wasla.ch)** | A verified, members-only network for Moroccans in Switzerland: introductions, groups and real-time chat, on Supabase with row-level security and 2FA. |
| **Matrix multiply** | 32× faster, from 0.357 s to 0.011 s, until the limit was the memory bus and not the code. Same lab: a histogram that ran 11× slower on 8 threads, then 3.9× faster once false sharing was gone. |
| **DKVS** | A key-value store over plain UDP: consistent hashing, tunable R, W and N quorums, and a two-phase protocol for concurrent clients. |
| **RISC-V CPU** | Interrupts and CSR instructions in about 1,300 lines of Verilog, plus Game of Life in RISC-V assembly. |
| **Wikispeedia** | Why players one click away from the target still miss it, across 76,000 games on a graph of 4,604 Wikipedia articles. |

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/wall-dark.gif"><img src="assets/wall-light.gif" width="60%" alt="A bar grows from 1x to 9x to 32x and keeps bumping into a dithered wall labelled memory bandwidth."></picture></p>

### Open source

I’ve helped out on two open-source Mac apps: [vorssaint-utils](https://github.com/vorssaint/vorssaint-utils/pulls?q=is%3Apr+author%3Aothmanehousni) and [Glance](https://github.com/jonnyoo/glance/pulls?q=is%3Apr+author%3Aothmanehousni), face unlock for the Mac.

### Hackathons

- **Winner of the Nexthink track and 3rd overall**, LauzHack 2026: [Molière](https://github.com/othmanehousni/lauzhack-2026), a mole in round spectacles that listens to your call and puts the right slide on the screen you share. When you can’t talk, its mime mode reads your lips and says the sentence aloud in your own cloned voice.
- **Best Product (CHF 5,000)** out of 900+ teams, START Hack Campus × Base 2025: [STARS](https://github.com/elazdi-al/starthack-2025), event tickets on Base with Solidity contracts and EIP-712 signing.
- **2nd place**, START Hack Tour Etherlaken 2026: [Radiant](https://github.com/elazdi-al/starthack-etherlacken), a health twin that never leaves the iPhone.
- **1st prize**, Junior Entreprise EPFL React Native Hackathon 2025: NewIt, the news summarised by an LLM.
- **Finalist**, Battle of the Apps 2025: [StudentConnect](https://github.com/StudentConnect-SwEnt/StudentConnect), an Android app built by a Scrum team of 7.

### Ask me about

- taking a product from an empty Postgres schema to something people use
- writing a CPU scheduler as a BPF program
- why a lock-free reader can be confidently wrong, and how to prove it can’t be
- what has to be true before an LLM grades real students
- the Aare’s temperature, at any time

### Toolbox

```
languages    TypeScript · Python · SQL · Kotlin · Swift · Java · C · Solidity
frontend     React · Next.js · TanStack Start · Tailwind · three.js · R3F
             React Native · Expo · Jetpack Compose · SwiftUI
backend      Node.js · Django · REST · Supabase · PostgreSQL · pgvector
             Firebase · Cloudflare Workers and Durable Objects
models       PyTorch · Hugging Face · vLLM · Qwen · RTMPose · CTC
agents       Mastra · MCP · LangGraph · RAG · Modal
low level    Linux kernel · BPF and sched_ext · RCU · OpenMP · pthreads
             herd7 and LKMM · RISC-V assembly · Verilog · Verilator
shipping     Git · GitHub Actions · Docker · Vercel · Playwright · Vitest
             JUnit · SonarCloud · Scrum
```

<sub>The lake follows your GitHub theme.</sub>
