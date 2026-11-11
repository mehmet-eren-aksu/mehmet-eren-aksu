### Hi, I'm Eren

I study **Industrial Engineering and Computer Engineering** (double major) at **Koç University**, Istanbul. I build small, measurable projects with LLMs and coding agents, and I care about checking whether things actually work before claiming they do.

**Interests:** AI engineering · LLM evaluation · coding agents · early-stage startups and venture capital

---

#### Projects

**[Türkiye Early-Stage Funding Map](https://github.com/mehmet-eren-aksu/tr-dealflow)** · [live map](https://mehmet-eren-aksu.github.io/tr-dealflow/)
An LLM pipeline that turns Turkish startup news into a structured deal database: 349 deals and 977 investor–deal pairs (Python, SQLite, Ollama / Claude).
I hand-labelled 50 articles to measure extraction accuracy: Claude got the round stage right in 41 of 44 cases, a local Gemma 3 4B in 11 of 44.
Main finding: 60% of reported Türkiye-linked rounds don't state the round stage.

**[Do code maps help coding agents adapt real repos?](https://github.com/mehmet-eren-aksu/repo-blueprints-vs-coding-agents)**
An A/B experiment on Claude Code agents. I built a task-blind skill that writes a code-verified "adaptation map" of a repo, then tested it on a real sqlfluff pull request merged after the models' knowledge cutoff, scored with the maintainers' own tests (18 hidden acceptance tests, 3,132 regression tests).
The map made no measurable difference, so I stopped the project and wrote up the method, results and lessons.
