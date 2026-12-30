# Changelog

Changes that people running homelabdash or writing plugins would notice. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.6.14] - 2026-12-30

### Security

- **ws 8.23.4** fixes two remote denial of service bugs in the WebSocket library the server uses (GHSA-8862-65x6-997w, GHSA-25qv-j4h4-x525).

### Changed

- **Dependencies updated**: ssh2 2.0.0, ajv 8.21 and newer icons on the server, Vue 3.5.48 on the page, and the build and test tools (Vite 8.4.6, TypeScript 7.1). The new glob and minimatch advisories in the build and test tools are fixed too. ssh2 2.0 no longer offers zlib compression by default; nothing else changes in how the dashboard works.

## [0.6.13] - 2026-12-15

### Security

- **ws 8.23.2** on the server fixes two ways a client of the WebSocket at `/api/ws` could stop the dashboard (GHSA-rx28-c24h-x234, GHSA-w7p6-25gg-jppr), and **jsonata 2.3.3** fixes two expressions that could exhaust memory or CPU (GHSA-5x6m-5jx3-q68p, GHSA-rh36-2cjc-63v9).

### Changed

- **Dependencies updated** within their versions: chokidar 6.0.1, express-rate-limit 8.7.6 and newer icon sets on the server, and the build and test tools (jsdom 31.3, Vite 8.4.3, ESLint 10.17). Nothing changes in how the dashboard works.

## [0.6.12] - 2026-12-05

### Changed

- **VPN quota bars show the traffic left**: next to the percent used, for example "28% (72.0 GB remaining) - expires 2030-01-01".

## [0.6.11] - 2026-12-04

### Changed

- **Dependencies updated**: jsonata 2.3.1 and ws 8.23.1 on the server, Vue 3.5.47 on the page, and the build and test tools (jsdom 31, Vite 8.4.1, ESLint 10.16). The glob and minimatch advisories in the build and test tools are fixed too. Nothing changes in how the dashboard works.

## [0.6.10] - 2026-11-30

### Changed

- **Dependencies updated** within their versions: express-rate-limit 8.7.5, jsonata 2.3.0 and ws 8.23.0 on the server, Vue 3.5.46 on the page, and the build and test tools. Nothing changes in how the dashboard works.

## [0.6.9] - 2026-11-26

### Added

- **The page opens even when the server is down.** The browser keeps a copy of the page and of the last tiles, so with the server off or hung you get the dashboard, dimmed, with "Offline, data from 14:02" in the header, instead of a proxy error or a page that never loads. It comes back to life on its own once the server answers. Needs HTTPS, or localhost.

## [0.6.8] - 2026-11-08

### Fixed

- **A group beside a stack** now shares the row evenly with it, so Now Playing no longer takes most of the width with one stream on.

## [0.6.7] - 2026-11-08

### Changed

- **Dependencies updated** within their versions: ws 8.22.1 and express-rate-limit 8.7.3 on the server, and the build and test tools. Nothing changes in how the dashboard works.

## [0.6.6] - 2026-11-08

### Fixed

- **Real flags on Windows.** Windows draws flag emoji, such as the one in a Clash node name, as two letters (SG). The page now brings a small font of flags (Twemoji, about 80 KB) and uses it only there.

## [0.6.5] - 2026-11-08

### Fixed

- **Cards inside a group share their rows evenly.** A group of separate cards, such as Network, is cut into balanced rows the way groups are, instead of filling the first row and stretching the last one or two cards across the page.

## [0.6.4] - 2026-11-08

### Changed

- **mihomo: the group over the node.** The group that picked the node shows on a small line above it, instead of "via ..." beside the label.
- **Names read at their normal spacing.** Text values such as a node name no longer use the tighter spacing meant for numbers.

## [0.6.3] - 2026-11-08

### Changed

- **mihomo: the node really in use.** When the group picks another group, such as a url-test "Auto", the summary shows the node that group chose, with "via Auto" beside the label, instead of the group's name.
- **minimatch 11.0.1** for the build tools, closing a Dependabot alert (nothing changes in the dashboard).

## [0.6.2] - 2026-11-07

### Changed

- **nvidia: each card is colored by its own temperature limits.** Temp turns red at the card's max operating temperature from `nvidia-smi -q` (93 °C for an RTX 3090, 98 °C for an RTX A4000) and yellow 5 °C below, instead of 80 and 90 °C for every card. A key locked to the old command keeps working with 80 and 90; to get the limits, lock it to the new line in the [nvidia README](plugins/nvidia/README.md#a-key-that-can-only-read-the-gpus).

## [0.6.1] - 2026-10-29

### Changed

- **A tile without a title or icon has no heading.** Alone in a group, the group's title is enough; an error still shows.

## [0.6.0] - 2026-10-29

### Added

- **Stacks of groups.** A `stack` in a section's groups puts its groups side by side when their row has room and under each other when it does not, so a group that comes and goes (Now Playing) can share its row with a column of smaller ones. Stacked groups split the height evenly. See [Stacking groups](docs/reference/CONFIG.md#stacking-groups).

## [0.5.3] - 2026-10-29

### Changed

- **Tautulli: who and how on their own line.** Each stream shows the title, then the user, player and play mode under it, then the progress bar, instead of squeezing them beside the title.

### Fixed

- **A cut-off list line can be read.** Hovering a row's title or the line under it shows the whole text.

## [0.5.2] - 2026-10-29

### Fixed

- **Two or three numbers stay on one line.** When a merged card is too narrow, its panels move under each other first; before, a block like Disk (used, free) became two lines of one number with empty room beside them.

## [0.5.1] - 2026-10-28

### Fixed

- **No jumble while the page opens.** A section stays hidden for the frame it takes to plan its rows, instead of showing its cards in the wrong rows first.

## [0.5.0] - 2026-10-28

### Changed

- **Rows fill the page exactly.** The browser now sizes each card from its content and every row shares out what is left, instead of rounding cards up to 24 columns, so cards no longer end on an empty block. Rows still keep the order of the config, and only change while the page is open when a card grows.
- **Cards wrap rather than cut.** A card too narrow for its numbers puts them on more rows (four as 2x2, three as 2+1), and the panels of a merged card move under each other if that is not enough, at any screen width.
- **A tile's `width` is a share of its group's row** of tiles, no longer of the page. A group's `width` is unchanged.

## [0.4.2] - 2026-10-28

### Fixed

- **An open dashboard picks up an update by itself.** After the server is updated, a page that was already open reloads when it reconnects, instead of running the old page code until you refresh it.

## [0.4.1] - 2026-10-28

### Fixed

- **A narrow merged card wraps its numbers instead of cutting them off.** When its panels do not fit, the one with the most numbers breaks into rows first (four as 2x2, three as 2+1), on a phone too, so every value and title stays readable.

## [0.4.0] - 2026-10-28

### Added

- **Set the width of a group or a tile.** `width: 45%` gives it that share of the row, and groups with a width stay on one row while they add up to 100%. Without one, tiles keep sizing themselves from their numbers. See [Setting widths](docs/reference/CONFIG.md#setting-widths).

### Fixed

- **The numbers of a tile share its width evenly again.** 0.3.1 gave spare room to every number but the last, so cells came out uneven. In a merged card, spare room now goes to each panel by how many numbers it holds, so a one-number panel no longer grows as much as a four-number one.
- **Rows keep the order of the config.** When two arrangements filled the page equally well, a group could drop to the next row although it fit on the one before.

## [0.3.1] - 2026-10-28

### Fixed

- **No more empty space at the end of a card.** Spare width used to collect after a tile's last number. It now spreads between the numbers, and a single number in a merged card stays as narrow as it needs.
- **Titles in merged cards are no longer cut short.** A panel holding one number, such as CPU, is always wide enough for its title, so it no longer reads "C...".

## [0.3.0] - 2026-10-28

### Changed

- **homelabdash runs on Node.js 26.** The Docker image is built on `node:26-alpine`. Running from source now needs Node.js 26.

## [0.2.1] - 2026-10-28

### Changed

- **Dependencies are up to date.** The image ships chokidar 6, which watches the config folder for hot reload, and newer icon sets. Nothing changes in your config.
- **Plugin errors keep their cause.** When AdGuard Home, HTTP JSON, Nginx Proxy Manager or Unraid turn an error into a clearer message, the original error stays attached, so `/api/debug` and the logs still show where it came from.

## [0.2.0] - 2026-10-28

### Added

- **An AI server on the dashboard: llama-swap, nvidia and comfyui plugins.** llama-swap shows the loaded model, how fast it generates (live while a request runs, estimated from the bytes it streams), how many requests are running, and the GPU, CPU and memory gauges it reports; it never loads a model. nvidia reads each GPU from `nvidia-smi`, over an SSH key that can be locked to that one command. comfyui shows whether it is generating, the queue and the last jobs, and alerts on failed ones, without showing prompts or images. With `allowControl`, llama-swap can unload a model and comfyui can interrupt a job or free its VRAM.
- **Home Assistant plugin.** Lights, switches, sensors, thermostats and people as rows or numbers, a summary of the home, and the updates waiting to be installed. Tiles follow state changes live over Home Assistant's WebSocket API, and with `allowControl` lights, switches, fans, input booleans and automations get an on and off button. See [its README](plugins/homeassistant/README.md).
- **Stop a Plex stream from the dashboard.** With `allowControl: true` on a Tautulli source, each stream playing now gets a Stop button, and `stopMessage` sets what the viewer sees on their player. See [its README](plugins/tautulli/README.md).
- **Buttons that are hard to undo ask first.** A plugin can give a button a `confirm` question: the first click shows it on the button in red, and only a second click within four seconds runs it. Stop on Plex streams and the unload buttons use it.
- **A stat can show two readings.** An item's `detail` is drawn beside its label, so VRAM reads 52% with 12.4 / 24.0 GB next to it, and a missing number keeps its unit (-- tok/s). See [Views](docs/reference/VIEWS.md).
- **The Unraid status tile has links.** The unread count opens the Unraid dashboard, where the bell lists the notifications, and the array state opens the Main tab.

### Changed

- **Page tabs are easy to spot.** With several pages, the header shows the tabs beside the title, the open one in full colour with an accent line under it, and on a phone they get a row of their own.
- **The Unraid template moved** to [xiaodoudou/unraid-templates](https://github.com/xiaodoudou/unraid-templates), where Community Applications picks it up, and gained an icon and screenshots. [Deploying](docs/operations/DEPLOY.md#unraid) shows how to load it by hand.

### Security

- **Password guessing is slowed down.** With `settings.auth` set, 20 refused logins within a minute get an address turned away for the rest of that minute, over HTTP and the WebSocket alike, and every address is capped at 1200 requests a minute. See [Deploying](docs/operations/DEPLOY.md#a-password).
- **SSH keys of the dashboard get their own guide.** [The ssh plugin](plugins/ssh/README.md#an-account-that-can-only-do-this) explains how to give each key an account with no sudo and a forced command, so a leaked key can only run that one read.
- **Two dependencies are patched** against advisories published after 0.1.0: body-parser 2.4.0 fixes a denial of service through a compressed request body, and fast-uri 3.1.9 fixes how some URLs are parsed while the config is validated.

## [0.1.0] - 2026-10-13

The first public version.

### Added

- **The whole dashboard is one YAML file.** Sources connect to your services, tiles show views of them, and sections and groups arrange the tiles. The page follows every save. `homelabdash validate` reports each problem with its file, line and key, and a mistake only switches off the source or tile it's in while the rest keeps running. See [the config reference](docs/reference/CONFIG.md).
- **Tiles take the width their numbers need.** Widths are measured from the widest value a format can take, so a value changing never shifts the page, and there are no column counts to keep in sync. Groups sit side by side under a section title.
- **Related tiles can share a card, and alerts can live in the header.** `merge: true` draws a group as one card: single numbers become compact cells, anything else keeps its full view. `placement: top` turns the alerts into chips in the header that open the full list, so the page doesn't move as alerts come and go. Both adapt to phones.
- **Everything updates live.** The server polls each source on its own interval and pushes changes over a WebSocket, and Docker events, SSH log tails and upstream streams update their tiles as things happen. If the connection drops or goes quiet (after a laptop sleeps, say), the page reconnects on its own.
- **Tiles can graph their last hour.** `graph: true` draws a line under each value, on fixed scales so a bit of noise doesn't look like a spike. The history survives restarts.
- **Dismissed alerts stay dismissed everywhere.** Plugins raise alerts, the builtin `alerts` source gathers them, and a dismissal is kept on the server, across browsers and restarts, until the alert stops firing.
- **16 plugins come built in:** AdGuard Home, apcupsd, the arrs (Radarr, Sonarr, Lidarr, Readarr), Docker, Glances, any JSON API (`http-json`), mihomo, Nginx Proxy Manager, OpenWrt, qBittorrent, SABnzbd, Seerr, SSH, proxy subscription quotas, Tautulli and Unraid. Buttons that change something upstream stay off until you set a flag. See [the plugin list](docs/reference/PLUGINS.md).
- **You can write your own plugins.** A plugin is a folder with an `index.js`, running in its own worker thread. `homelabdash plugin new`, `run`, `test` and `capture` scaffold one, show what it renders, check it against the contract and record real responses as fixtures. See [Writing a plugin](docs/extending/PLUGINS.md).
- **Secrets stay on the server.** `${secret:NAME}` reads `secrets.yaml`, an environment variable or a Docker secret, only inside a source's settings, and secret values are scrubbed from errors, logs and the debug API.
- **The dashboard can sit behind a login.** `settings.auth` takes a password or the header of an identity proxy such as Authentik or Authelia. Requests that change something must come from the dashboard's own origin, which still works behind proxies that drop the port from the `Host` header.
- **It ships as a Docker image** for amd64 and arm64, running as a non-root user with a health check, along with a docker compose example and an Unraid template. See [Deploying](docs/operations/DEPLOY.md).
- **It needs Node.js 24.** The image runs on it, and so does a clone: `npm install` builds the page (Vue 3 with Vite) once, and `npm run dev` serves it with hot reload.
- **Coding agents get skills.** The repository is a Claude Code plugin marketplace with skills to write plugins, edit the config and deploy, and `AGENTS.md` describes the code for any agent.
- **A showcase runs on fake services.** `npm run dev:showcase` starts a full homelab against recorded responses, and `npm run docs:screenshots` takes the documentation pictures from it.

[Unreleased]: https://github.com/xiaodoudou/homelabdash/compare/v0.5.1...HEAD
[0.5.1]: https://github.com/xiaodoudou/homelabdash/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/xiaodoudou/homelabdash/compare/v0.4.2...v0.5.0
[0.4.2]: https://github.com/xiaodoudou/homelabdash/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/xiaodoudou/homelabdash/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/xiaodoudou/homelabdash/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/xiaodoudou/homelabdash/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/xiaodoudou/homelabdash/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/xiaodoudou/homelabdash/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/xiaodoudou/homelabdash/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/xiaodoudou/homelabdash/releases/tag/v0.1.0
