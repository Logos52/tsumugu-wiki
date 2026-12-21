# tsumugu-wiki

A Quartz v4 fork that publishes Traditional Chinese learning material to GitHub Pages at [logos52.github.io/tsumugu-wiki](https://logos52.github.io/tsumugu-wiki/). The site home and the `zh-Hant` landing redirect to [logos52.github.io](https://logos52.github.io), while the older learning bundles and demos remain hosted under their direct paths.

## Status

Parked, not dead. The last content commit landed on June 11, 2026; newer commits only maintain dependencies, tests and CI checks. Traditional Chinese stays on the surface everywhere, while Simplified forms are stored hidden and never shown to readers.

## What lives here

- 7 YouTube video reading bundles under `content/zh-Hant/sources/videos/`
- GSM1 and GSM2 course vocabulary under `content/zh-Hant/gsm1` and `content/zh-Hant/gsm2`
- 15 pedagogy pages under `content/zh-Hant/meta/pedagogy/`
- 819 MP3 pronunciation clips
- The encoding-dictionary demo at `quartz/static/dict-demo/`
- `ARCHITECTURE.md`, the June 2026 design spec with a status block at the top listing what shipped and what did not

## How this fits in Tsumugu

| Project | Visibility | Role |
|---|---|---|
| [tsumugu-wiki](https://github.com/Logos52/tsumugu-wiki) (this repo) | Public | Parked Quartz v4 site holding older Traditional Chinese reading bundles, pedagogy pages, pronunciation clips and the dictionary demo |
| [tsumugu-webapplets](https://github.com/Logos52/tsumugu-webapplets) | Public | Active Rust and WebAssembly browser practice applets, live at [logos52.github.io/tsumugu-webapplets](https://logos52.github.io/tsumugu-webapplets/) |
| Tsumugu Encoding Dictionary | Private repo, live at [tsumugu-ed.com](https://tsumugu-ed.com) | Character, word and grammar reference dictionary |
| Tsumugu Core | Private repo, live at [tsumugu.cc](https://tsumugu.cc) | Graded Traditional Chinese reading site with English and Vietnamese rails |
| Cast voice generation, Story Board, macOS reader | Private repos | Offline cast voice rendering, local story planning tool and planned macOS reader |

## Build, check and deploy

Requires Node.js 22 or newer and npm 10.9.2 or newer (see `package.json`). When parked, `node_modules` is removed; reinstall from the lockfile before building.

```bash
npm ci
npx quartz build --serve
```

Checks and tests:

```bash
npm run check   # tsc --noEmit && prettier --check
npm test        # tsx --test
npm run format  # prettier --write
```

Deployment runs through `.github/workflows/deploy.yml` on push to `main`.

## Repo layout

```text
content/     published Traditional Chinese bundles, vocabulary and pedagogy pages
quartz/      Quartz v4 static site generator code and static assets (including dict-demo/)
docs/        Quartz documentation
scripts/     helper scripts for publishing and demo rendering
```

## Licences and rights

Upstream Quartz code is under the MIT License (jackyzha0; see [LICENSE.txt](LICENSE.txt) and [quartz.jzhao.xyz](https://quartz.jzhao.xyz)). This is a fork, not the upstream repository.

Own content in this repository is all rights reserved, with no content licence chosen. Own-content paths are listed in [CONTENT-RIGHTS.md](CONTENT-RIGHTS.md). A paid version may follow, and nothing here blocks it.
