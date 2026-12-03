# GitHub profile upgrade: proposal (not applied)

Nothing here has been changed on GitHub. Each item waits for Bruno's yes.

## 1. Profile README (`banzaki/banzaki`)

Today it is in Portuguese, names "API do Claude" in the stack and has a "how I work" line that
reads as process talk. Proposed replacement, in English (recruiters for remote roles read
English; the LinkedIn is in English too):

```markdown
### Hi, I'm Bruno 👋

Software developer in São Paulo. I've been writing code since 2020, when I studied Systems
Analysis & Development at IFSP. After five years next to engineering teams (QA at BairesDev,
IT support at Concentrix, product operations at Revolut), I now build and ship my own software.

**Some of what's here**

| Project | What it is | Stack |
|---|---|---|
| [lead-hunter](https://github.com/banzaki/lead-hunter) | Finds local businesses that need a website, scores them and plans the day's contacts. 84 tests. | Python, SQLite, open map data |
| [great-battles](https://github.com/banzaki/great-battles) | Interactive map of 358 battles with animated army diagrams. [Live](https://banzaki.github.io/great-battles/) | JavaScript, Leaflet, SVG |
| [warzil](https://github.com/banzaki/warzil) | Satirical strategy game on the map of Brazil, online for 2–4 players. [Live](https://warzil.com.br) | React, Cloudflare Workers |
| [stoic-oracle](https://github.com/banzaki/stoic-oracle) | Talk with three Stoic philosophers, every quotation traced to its source. [Live](https://stoic-oracle-eosin.vercel.app) | Next.js, TypeScript, Redis |
| [porteiro](https://github.com/banzaki/porteiro) | Browser extension that asks why before it opens a distracting site. | JavaScript, Manifest V3 |
| [caderno-de-leitura](https://github.com/banzaki/caderno-de-leitura) | Local reading app with a PDF/EPUB reader where highlights become notes. 39 tests. | Node.js, SQLite |

**Stack:** JavaScript · TypeScript · Python · React · Next.js · Node.js · SQL/SQLite · Cloudflare Workers

[Portfolio](#) · [LinkedIn](https://linkedin.com/in/brunoqueiroz2024) · qbbruno@gmail.com
```

(The Portfolio link is filled in once the portfolio has an address.)

## 2. Pinned repositories (6)

Today nothing is pinned. Proposed, chosen for range (six different kinds of project, five
stacks), not for a single star:

1. lead-hunter (Python tool, tests, real use)
2. great-battles (web app, live)
3. warzil (game, real-time online, live)
4. stoic-oracle (Next.js/TypeScript, live, CI)
5. porteiro (browser extension)
6. caderno-de-leitura (Node.js desktop app, tests)

Pinning is done by hand on the profile page ("Customize your pins"); there is no API for it.

## 3. Per-repository fixes

| Repo | Problem today | Proposed fix |
|---|---|---|
| great-battles | Description says 217 battles; README says 358. No topics. | Description "Interactive map of 358 battles, from Megiddo to Bakhmut, with animated army diagrams (EN/PT)". Website = Pages URL. Topics: `javascript` `leaflet` `svg` `history` `interactive-map` `github-pages`. |
| warzil | No website field, no topics, README title and no screenshot at the top. | Website `https://warzil.com.br`. Topics: `react` `vite` `cloudflare-workers` `durable-objects` `game` `multiplayer`. Add a gameplay screenshot at the top of the README. |
| stoic-oracle | No topics. | Topics: `nextjs` `typescript` `redis` `retrieval` `vercel`. |
| porteiro | No topics. | Topics: `chrome-extension` `manifest-v3` `javascript` `productivity` `focus`. |
| caderno-de-leitura | No topics; README opens "for Don Bruno". | Topics: `nodejs` `sqlite` `pdfjs` `epub` `reading`. First line: "A local reading notebook…" without the nickname. |
| lead-hunter | Good already (description, topics, screenshot). | Nothing. |
| job-sniper | No topics. | Topics: `typescript` `nodejs` `sqlite` `telegram-bot` `automation`. |
| sobrou-app | README is one line in Portuguese; no topics; no website field. | Short English README with a screenshot and what it calculates. Website = Pages URL. Topics: `javascript` `calculator` `ecommerce`. |
| mapa-de-lotes-demo | README is two lines, no description, no screenshot. | Description "Clickable land-development site plan for phones (demo, fictional data)". Website = Pages URL. README screenshot. |
| mimoverso | No description, no README. | Description "Catalog site for a small 3D-printing studio". Website = Pages URL. Short README with a screenshot. |
| projetos-mimoverso | README in Portuguese with broken accents (encoding), written as a note to a family member; draft. | Make it private, or fix the encoding and rewrite the README in English. Recommendation: private. |
| My-journey | Old portfolio README that shows only Stoic Oracle and leads with "AI-powered experiences". Contradicts the new story. | Archive it, or make it private. Recommendation: private. |
| banzaki | See section 1. | Replace README. |

## 4. Order of work once approved

1. Descriptions, websites and topics (`gh repo edit`, reversible, five minutes).
2. Profile README.
3. Pins (by hand, on the profile page).
4. README screenshots for warzil, sobrou-app, mapa-de-lotes-demo, mimoverso.
5. Visibility changes for projetos-mimoverso and My-journey.
