# loopx-project.github.io

Origin-root discovery and redirect repository for `https://loopx-project.github.io/`.

## Purpose

GitHub Pages serves the main [LoopX](https://github.com/loopx-project/loopx) public website under `https://loopx-project.github.io/loopx/`. Because web crawlers and AI search agents resolve `/robots.txt` and `/llms.txt` at the origin root (`https://loopx-project.github.io/`), this repository publishes:

- [`/robots.txt`](https://loopx-project.github.io/robots.txt) — points crawlers to the canonical sitemap index `https://loopx-project.github.io/loopx/sitemap.xml`.
- [`/llms.txt`](https://loopx-project.github.io/llms.txt) — points AI search engines and coding agents to [`/loopx/skill.md`](https://loopx-project.github.io/loopx/skill.md), documentation, Developer Book, and engineering blog.
- [`/index.html`](https://loopx-project.github.io/) — redirects root visitors to the canonical website `https://loopx-project.github.io/loopx/` while preserving query parameters and fragments.

All product source code, documentation, and website assets remain in [`loopx-project/loopx`](https://github.com/loopx-project/loopx).
