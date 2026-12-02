# Ant Run Game

[![CI](https://github.com/adrianeyre/ant-run/actions/workflows/ci.yml/badge.svg)](https://github.com/adrianeyre/ant-run/actions/workflows/ci.yml)
[![Coverage](https://codecov.io/gh/adrianeyre/ant-run/graph/badge.svg?branch=master)](https://codecov.io/gh/adrianeyre/ant-run)
[![Release](https://github.com/adrianeyre/ant-run/actions/workflows/release.yml/badge.svg?branch=master)](https://github.com/adrianeyre/ant-run/actions/workflows/release.yml)
[![Website](https://img.shields.io/website?url=https%3A%2F%2Fant-run.adrianeyre.co.uk&label=website)](https://ant-run.adrianeyre.co.uk)
[![Latest release](https://img.shields.io/github/v/release/adrianeyre/ant-run?sort=semver)](https://github.com/adrianeyre/ant-run/releases/latest)
[![Node](https://img.shields.io/badge/node-%3E%3D26-339933?logo=node.js&logoColor=white)](package.json)
[![pnpm](https://img.shields.io/badge/pnpm-%3E%3D12-F69220?logo=pnpm&logoColor=white)](package.json)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-FE5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org)
[![semantic-release](https://img.shields.io/badge/semantic--release-conventionalcommits-e10079?logo=semantic-release)](https://github.com/semantic-release/semantic-release)

#### Technologies: TypeScript, React, SCSS, Vite

## Index
* [Installation and Run](#Install)
* [Scripts](#Scripts)
* [Screen Shots](#Shots)
* [Play Ant Run](#Play)

## <a name="Install">Installation and Run</a>
Requires **Node 26** or newer and **pnpm 12** or newer.

* To clone the repo and run the game
```shell
$ git clone https://github.com/adrianeyre/ant-run
$ cd ant-run
$ pnpm install
$ pnpm start
```

The dev server runs on http://localhost:3000.

## <a name="Scripts">Scripts</a>
| Script | What it does |
| --- | --- |
| `pnpm start` | Vite dev server with hot reload |
| `pnpm build` | Typecheck, then build the production site into `dist/` |
| `pnpm preview` | Serve the built site locally |
| `pnpm typecheck` | `tsc --noEmit` |
| `pnpm lint` | ESLint over the repo |
| `pnpm format:check` | Prettier, check only (`pnpm format` writes) |
| `pnpm test` | Vitest, single run (`pnpm test:watch` to watch, `pnpm test:coverage` for coverage) |

Releases are cut by [semantic-release](https://github.com/semantic-release/semantic-release)
from conventional-commit messages on `master`, which also publishes the site to
GitHub Pages.

## <a name="Shots">Screen Shots</a>
[![Screenshot](https://raw.githubusercontent.com/adrianeyre/ant-run/master/src/images/screenshot1.png)](https://raw.githubusercontent.com/adrianeyre/ant-run/master/src/images/screenshot1.png "Game View")

[![Screenshot](https://raw.githubusercontent.com/adrianeyre/ant-run/master/src/images/screenshot2.png)](https://raw.githubusercontent.com/adrianeyre/ant-run/master/src/images/screenshot2.png "Game View")

## <a name="Play">Ant Run</a>
* [Ant Run](https://ant-run.adrianeyre.co.uk)
