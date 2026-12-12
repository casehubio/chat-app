# CLAUDE.md

**Name:** casehub-chat-app

## CaseHub Platform Context

This repo is one of 31 in the CaseHub platform — a multi-repo Quarkus/Java
infrastructure stack for accountable multi-agent AI systems. You are working
in ONE repo. Other repos own adjacent capabilities. Before designing anything,
check what already exists and where boundaries are.

**Pre-release discipline:**
- Best design is paramount — APIs can change across repos. No backward compatibility constraints.
- Right work in the right repo. Check platform docs first: does this already exist? Is this the right owner?
- Check decisions against the platform for coherence. Don't reinvent what another repo provides.

**Documentation — read via parent, write locally:**

Read all docs — including this repo's — through parent:
- `../parent/docs/INDEX.md` — start here, links to every repo and topic
- `../parent/docs/brief/PLATFORM-BRIEF.md` — full capability catalog
- `../parent/docs/repos/<name>/` — any repo's guides via submodule
- GitHub fallback: `https://raw.githubusercontent.com/casehubio/parent/main/docs/`

Parent aggregates all 31 repos as submodules under `docs/repos/<name>/`.
That includes this repo — don't follow links back into your own repo
through parent; you're already here.

Parent is READ-ONLY. Never commit or write to parent.

Write guide updates to this repo's local copies:
- `docs/guides/consumer-guide.md`
- `docs/guides/contributor-guide.md`

CI syncs local guides into parent's copies automatically.

---

## Project Type

**Type:** java
**Stage:** pre-release
**Stack:** Java 21 (on Java 26 JVM), Quarkus 3.39.3

---

## Work Tracking

**Issue tracking:** enabled
**Repository:** casehubio/chat-app

All commits reference an issue — `Refs #N` or `Closes #N`.

---

## Routing

| Artifact   | Destination | Notes |
|------------|-------------|-------|
| adr        | project     | `docs/adr/` — promoted at epic close |
| specs      | project     | `docs/specs/` — promoted at epic close |
| blog       | project     | `docs/blog/` — promoted at work end |
| plans      | workspace   | stay permanently |
| snapshots  | workspace   | stay permanently |
| handover   | workspace   | |

---

## What This Project Is

Chat workbench application — a runnable chat UI with qhorus runtime backend
(H2 for dev/demo), REST/WebSocket endpoints, and a casehub-pages frontend.
Integration-tier app wiring foundation components (qhorus-api, pages-auth,
casehub-mosaic-channel-activity) into a runnable chat experience.

---

## Build & Test

```bash
mvn clean install                    # backend only
mvn clean install -Pui               # with frontend
cd src/main/webui && npx vitest run  # frontend tests
```

**Versions:** Quarkus `3.39.3`, casehub `0.4-SNAPSHOT`. Bump together across all repos.

**GitHub Packages:** `server-id: github` at `https://maven.pkg.github.com/casehubio/*`

---

## Frontend Dependencies

Consumes casehub-pages and casehub-mosaic via Maven SNAPSHOT artifacts (WebJar pattern).
Do not use npm `file:` references — they break in CI.

**Local dev:** after changing pages or mosaic, run `yarn build && mvn install` in the
source repo to publish the SNAPSHOT to `~/.m2`.

---

## IntelliJ MCP Tools

Two servers available: `mcp__intellij__*` and `mcp__intellij-index__*`. Prefer
IntelliJ over Bash for all code navigation. Check availability at session start.

---

## Writing Style Guide

Blog and diary entries: load `~/claude-workspace/writing-styles/blog-technical.md` before drafting.
