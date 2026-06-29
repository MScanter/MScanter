### Hi, I'm Miles 👋

**AI Engineer** · 📍 Shanghai

I build LLM-powered systems end to end — multi-agent orchestration, agent tooling,
and model internals. I like going a layer deeper than the framework: real
concurrency in the orchestrator, hand-rolled SSE token streaming, transformer
architectures reimplemented from scratch.

📫 miles_011@foxmail.com

---

### Selected work

**[agent-team](https://github.com/MScanter/agent-team)** · Rust · Tauri · React<br>
Multi-agent orchestration desktop app with 4 collaboration modes (Roundtable /
Pipeline / Debate / Freeform). Real control plane — pause / stop / live token
budget — and end-to-end token streaming over OpenAI- and Anthropic-compatible
SSE. Everything runs locally; bring your own key.

**[deepseek-v4-candle](https://github.com/MScanter/deepseek-v4-candle)** · Rust · candle<br>
From-scratch reference implementation of the DeepSeek-V4 architecture — mHC,
hybrid attention, MoE, FP4/FP8, YaRN. Toy-scale, but numerically parity-tested
against the reference and built test-first.

**[nanograd](https://github.com/MScanter/nanograd)** · Python · NumPy<br>
A tiny reverse-mode autodiff engine — backprop, an MLP, and self-attention built
and gradient-checked from scratch. The "know what the framework does under the
hood" project.

**[XCoder](https://github.com/MScanter/XCoder)** · Python<br>
A LangChain-powered CLI coding agent with smart context management, inspired by
Claude Code. Works with DeepSeek, OpenAI, and Claude.

---

### Open-source contributions

- **[Nomi](https://github.com/aqm857886159/Nomi)** (local-first AI video creation app · 230+★) — fixed a timeline bug where `normalizeClip` used `frameCount` to stretch the `endFrame` of video/audio clips. [PR #6](https://github.com/aqm857886159/Nomi/pull/6) · merged

---

<img height="140" alt="Most-used languages"
  src="https://github-readme-stats.vercel.app/api/top-langs/?username=MScanter&layout=compact&hide_border=true&langs_count=8" />
