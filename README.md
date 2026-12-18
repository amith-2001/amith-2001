<a href="https://portfolio-red-two-22.vercel.app"><img src="assets/hero.svg" width="100%" alt="Amith Ramaswamy, AI engineer in San Francisco. I build speech and LLM systems that run in production, and the evals that show when a change made them worse."></a>

I lead a team of three AI engineers at Saince. We've shipped four production systems: an LLM platform that routes each task to the right model, a tool-calling agent, a speech pipeline that fuses two ASR systems, and the LLM-as-judge framework every release has to pass.

The evals are the part I care about most. Shipping a model is the easy bit. Knowing whether the next change broke it is the hard part, and I've built that layer for both text and audio.

<img src="assets/numbers.svg" width="100%" alt="Results at Saince: output faithfulness up from 50% to 90%, entity F1 on speech transcripts up from 20% to 94%, word error rate down from 49.7% to 36.8%. Also 300 documents a day through the LLM platform and 80% less time on manual documentation.">

### Built in the open

<p>
<a href="https://github.com/amith-2001/heard-sf"><img src="assets/card-heard-sf.svg" width="49%" alt="Heard SF: a civic listening dashboard for San Francisco. Resident voices in any language, one AI agent per community, and a council decision simulator."></a>
<a href="https://github.com/amith-2001/EchoQuant"><img src="assets/card-echoquant.svg" width="49%" alt="EchoQuant: a fully local speech-to-speech agent (faster-whisper, llama.cpp, XTTS) over WebSockets, with latency measured at every stage."></a>
</p>
<p>
<a href="https://github.com/amith-2001/Research-Temporal_LTU"><img src="assets/card-temporal-ltu.svg" width="49%" alt="Temporal LTU, my M.S. thesis: LoRA fine-tuning of an audio-language model to separate overlapping ship and marine-mammal sounds."></a>
<a href="https://github.com/amith-2001/project_audio"><img src="assets/card-audioplayground.svg" width="49%" alt="AudioPlayground: upload a clip and watch its Fourier transform, mel spectrogram and MFCCs take shape."></a>
</p>
<p>
<a href="https://github.com/amith-2001/avocado_and_host"><img src="assets/card-avocado.svg" width="49%" alt="Avocado and Host: turns trending Reddit and Twitter topics into multi-host podcasts with LLM-written scripts and synthesized voices."></a>
<a href="https://github.com/amith-2001/agenthon"><img src="assets/card-gift-quest.svg" width="49%" alt="Gift Quest, a hackathon build: a family treasure hunt that six agents turn into sealed gifts, with every secret held in 1Password and never shown to the model."></a>
</p>

### How I work

- **Evals before features.** Rubrics, faithfulness checks and regression tracking go in first, so every change comes with a number.
- **Agents with the important rules in code.** Multi-step tool calling, retrieval and self-correction, with approvals, money and secrets enforced outside the model.
- **Speech end to end.** ASR fusion, WER and entity-F1 harnesses, audio-language models and local speech-to-speech loops.

Before Saince I did an M.S. in Data Science at UMass Dartmouth. My thesis taught an audio-language model to tell overlapping ship and whale sounds apart.

[Portfolio](https://portfolio-red-two-22.vercel.app) · [LinkedIn](https://www.linkedin.com/in/amith-ramaswamy/)
