# build-logs

Build logs from Ken Van Vorhis. How I design and build AI systems that run real businesses, starting with an exotic car rental company. The steps, what broke and how the pieces connect.

## What this is

I'm not a developer. I design the systems and I build them with AI. Every time something real gets built, it gets a build log. Each log covers what was built, how it connects to everything else, the steps in order, what broke and how it got fixed.

These aren't tutorials written after the fact. They're the record of work that's running in a real company right now.

## How it's organized

One file per build log. Every log starts with the same fields.

- `id` never changes
- `date` is the day it was built
- `entity` is the business or brand it belongs to
- `system` is the machine it's a part of
- `status` is planned, in progress or shipped
- `builds_on` points to the earlier logs it depends on
- `video` and `articles` link to where I talk about it

A log only shows up here after I've made a video about it.

## Where to follow along

- YouTube: the video for each build ([@KenVanVorhis](https://www.youtube.com/@KenVanVorhis))
- LinkedIn: an article on the concept ([kenvanvorhis](https://www.linkedin.com/in/kenvanvorhis))
- X: an article on how it was built ([@KenVanVorhis](https://x.com/KenVanVorhis))
- Claude: the public artifacts I've published from these builds ([claude.ai/u/kenvanvorhis](https://claude.ai/u/kenvanvorhis))
- Website: who I am and everything in one place ([kenvanvorhis.com](https://kenvanvorhis.com))

## Build logs

### google-workspace

- [One Google login split into an account for each brand, inside one Workspace](google-workspace/2026-12-06-one-login-split-into-an-account-for-each-brand.md) (2026-12-06, shipped)

### website

- [103 make-in-a-city pages built, written, linked and published in one day](website/2026-12-03-103-make-in-a-city-pages-in-one-day.md) (2026-12-03, shipped)
- [The answers moved to the top of every page, and a map of the searches where my own pages compete](website/2026-12-01-answers-at-the-top-and-a-map-of-competing-pages.md) (2026-12-01, shipped)

### competitor-intel

- [Two competitor collectors, one shared list and one weekly analyst](competitor-intel/2026-11-09-two-collectors-one-list-one-analyst.md) (2026-11-09, shipped)

### vault

- [My AI's memory moved into a private GitHub repo that every tool reads](vault/2026-11-08-ai-memory-in-a-private-github-repo.md) (2026-11-08, shipped)

### entity-graph

- [An entity graph for my AI's memory: attribution, typed relationships and dated facts](entity-graph/2026-11-14-an-entity-graph-for-my-ai.md) (2026-11-14, shipped)

### content-pipeline

- [Nine publishing agents collapsed into four: one writer per brand, one publisher per platform](content-pipeline/2026-11-17-nine-agents-into-two-writers-and-two-publishers.md) (2026-11-17, shipped)
- [Build logs to video topics to articles to a public repo](content-pipeline/2026-11-16-build-logs-to-video-topics-to-a-public-repo.md) (2026-11-16, in progress)
- [A blog writer and a LinkedIn publisher that run on a schedule from voice notes](content-pipeline/2026-11-15-blog-and-linkedin-publisher.md) (2026-11-15, shipped)
- [One record per video, and a LinkedIn article written from it](content-pipeline/2026-11-10-video-record-and-linkedin-article.md) (2026-11-10, shipped)

### platform-profiles

- [One ranked list of every backlink and AI citation source, scored two ways](platform-profiles/2026-11-23-one-ranked-list-of-backlinks-and-ai-citation-sources.md) (2026-11-23, shipped)
- [One brand description pushed to every platform](platform-profiles/2026-11-16-one-brand-description-every-platform.md) (2026-11-16, shipped)
- [A map of every editable field on every profile the company controls](platform-profiles/2026-11-11-a-map-of-every-profile-field.md) (2026-11-11, shipped)
