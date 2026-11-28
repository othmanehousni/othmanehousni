<a href="https://othmanehousni.com">
  <picture>
    <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: reduce)" srcset="assets/lake-night.png">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/lake-day.png">
    <source media="(prefers-color-scheme: dark)" srcset="assets/lake-night.gif">
    <img src="assets/lake-day.gif" width="100%" alt="Othmane Housni, above a one-bit drawing of Lake Geneva and the Alps seen from Lausanne, with a red sun glittering on the water.">
  </picture>
</a>

I work on two floors of the stack. Downstairs: kernels, schedulers, caches and the memory bus. Upstairs: language models, and everything it takes before people can rely on what they write. I study computer systems at EPFL, in Lausanne, and I’m looking for a **summer 2027 internship**.

[othmanehousni.com](https://othmanehousni.com) · [LinkedIn](https://www.linkedin.com/in/othmanehousni/) · [othmanehousni10@gmail.com](mailto:othmanehousni10@gmail.com)

### Where my hours go

- **Making LLM grading trustworthy** for EPFL’s software engineering course, at the [Dependable Systems Lab](https://dslab.epfl.ch). The model drafts the feedback, the score never depends on it, and a coach always has the last word. About 6,120 drafts an edition.
- **Teaching a model to read sign language** with the [EPFL AI Team](https://epflaiteam.ch). My part is the data: 1,645 hours of American Sign Language video, reduced to body and hand landmarks.
- **An MSc in computer systems**, and, as a teaching assistant, coaching student Scrum teams that build Android apps.

### The hard part

Every project has one problem that decides whether it works. These are mine.

| | |
| :-- | :-- |
| **Steve** | Letting a language model write feedback for 170 students without ever letting it decide a grade. |
| **NL2SQL** | The clauses every candidate query gets wrong together. A gated repair step took BIRD Mini-Dev from 51.8% to 63.2% with 49% fewer LLM calls. [Report](https://othmanehousni.com/reports/chase-sql-contract-gap-regeneration.pdf) |
| **A CPU scheduler** | Favouring short bursts of work, but only within bounds, as a sched_ext policy in BPF. |
| **Matrix multiply** | Knowing when to stop. 32× faster, until the limit was the memory bus and not the code. |
| **DKVS** | Getting nodes to agree over plain UDP: consistent hashing and tunable R, W and N quorums. |
| **[Sunbar](https://github.com/othmanehousni/Sunbar)** | Pushing a MacBook’s display past its usual brightness from the menu bar, with one filter inside WindowServer. |
| **[GeoLausanne](https://github.com/othmanehousni/geolausanne)** | A whole city rebuilt in voxels from swisstopo data, running in a browser tab. |
| **[swiss](https://github.com/othmanehousni/swiss-cli)** | Trains, grocery prices, health premiums and the Aare’s temperature, one command each. |

### For the community

Outside class I build for the people around me: [Wasla](https://wasla.ch), a verified network for Moroccans in Switzerland; [APML](https://apml.ch), the site of EPFL’s Moroccan students; and the [EPFL AI Team](https://epflaiteam.ch)’s site.

### Weekends, on a deadline

Best Product out of 900+ teams at START Hack Campus × Base, with [STARS](https://github.com/elazdi-al/starthack-2025), event tickets on Base. Second at START Hack Tour Etherlaken, with [Radiant](https://github.com/elazdi-al/starthack-etherlacken), a health twin that never leaves the iPhone. First at the Junior Entreprise EPFL React Native Hackathon, with NewIt.

### Ask me about

- writing a CPU scheduler as a BPF program
- why text-to-SQL candidates fail together, and how to repair them
- turning hours of video into something a model can learn from
- what has to be true before an LLM grades real students
- Swiss open data

### Toolbox

```
low level   C · BPF · OpenMP · Verilog · RISC-V
models      Python · vLLM · Qwen · RTMPose · Mastra · Modal
products    TypeScript · Next.js · Supabase · three.js · Swift · Kotlin
```

<sub>The lake follows your GitHub theme.</sub>
