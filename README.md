### Luis Albinati

Product + engineering. I build small, opinionated tools for problems I actually have at home — most expose an MCP surface so Claude can drive them end-to-end.

If I'm not going to use it in my own life, I don't ship it.

---

**Currently shipping**

- ⚡ [**home-energy-manager**](https://github.com/albinati/home-energy-manager) — MILP planner for a UK home on Octopus Agile + Fox ESS battery + Daikin Altherma heat pump. PuLP solves a 96-slot horizon every few minutes; 75-tool MCP surface; closed-loop replay as a regression gate.
- 🧭 [**kelly-travel-planner**](https://github.com/albinati/kelly-travel-planner) — Group trip planner. Declare a trip in Markdown, get a curated Eurostar + Airbnb shortlist with party-size warnings. No API keys: `pyairbnb` + stealth Patchright. Stdio MCP server included.
- 📸 [**tapestry-photo-scrapper**](https://github.com/albinati/tapestry-photo-scrapper) — Mirrors a Tapestry Journal nursery account into a Google Photos album with diary-derived captions. Idempotent, content-hash dedup, runs as a 256 MB one-shot container.
- 🎙️ [**audioSummaryGPT**](https://github.com/albinati/audioSummaryGPT) — Whisper transcription + GPT summarisation pipeline. Older project, still useful.

**Recurring themes**

LP/MILP solvers · MCP servers · scrapers that pretend to be browsers · small idempotent containers · MPC + closed-loop replay · UK home automation

---

**Reach**

[albinati.com.br](https://albinati.com.br) · [@luisalbinati](https://twitter.com/luisalbinati) · [luis.albinati@gmail.com](mailto:luis.albinati@gmail.com)
