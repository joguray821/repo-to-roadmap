# repo-to-roadmap

**Paste any codebase. Get a 7-day learning roadmap.**
**任意代码仓库，一键变成 7 天学习路线。**

Stop staring at a folder tree. `repo-to-roadmap` scans a repository and
generates a practical plan: what it is, where to start, which 10 files to
read first, and what to do on each of the next 7 days — plus a compact
context block you can hand to Claude Code, Codex, or Cursor.


[![Python](https://img.shields.io/badge/python-3.10%2B-blue)](#quick-start)
[![Dependencies](https://img.shields.io/badge/dependencies-none-green)](#quick-start)
[![License](https://img.shields.io/github/license/joguray821/repo-to-roadmap?color=orange)](LICENSE)

## Quick start

```bash
git clone https://github.com/joguray821/repo-to-roadmap
cd repo-to-roadmap
python3 repo_to_roadmap.py /path/to/any/repo -o ROADMAP.md
```

No dependencies. Python 3.10+ standard library only.

English output:

```bash
python3 repo_to_roadmap.py /path/to/any/repo --lang en -o ROADMAP.md
```

## What you get

- **项目速览 / At a glance** — languages, entrypoints, config files
- **目录地图 / Directory map** — what each top-level folder is for
- **先读这 10 个文件 / Read these 10 files first** — where the core lives
- **7 天计划 / 7-day plan** — one concrete task per day, ending with a PR
- **Agent 上下文 / Agent context** — a copy-paste block for coding agents

## Why

Learning an open-source project usually dies on day one: too many files,
no map. This tool gives you the map first, then a route.

## Roadmap

- [ ] GitHub URL input (clone + roadmap in one command)
- [ ] Architecture diagram (Mermaid) generation
- [ ] Agent Skill packaging for Claude Code / Codex
- [ ] Weekly example roadmaps for trending repositories
- [ ] Difficulty estimate and prerequisite checklist

## Contributing

Issues and PRs welcome. Especially: example roadmaps for projects you
learned, and language/framework detectors.

## License

MIT
