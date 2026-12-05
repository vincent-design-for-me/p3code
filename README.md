<p align="center">
  <img src="./assets/prod/t3-black-web-icon-192x192.png" width="80" height="80" alt="P3 Code logo" />
</p>

<h1 align="center">P3 Code</h1>

<p align="center">A private, telemetry-free control plane for coding agents.</p>

<p align="center">
  <a href="https://github.com/vincent-design-for-me/p3code/releases/latest/download/P3-Code-arm64.dmg"><strong>Download for macOS (Apple Silicon)</strong></a>
  ·
  <a href="https://github.com/vincent-design-for-me/p3code/releases">All versions</a>
  ·
  <a href="#highlights">Highlights</a>
</p>

> **P3 Code is an unofficial fork of the [T3 Code](https://github.com/pingdotgg/t3code) source code.**
> It is not affiliated with, endorsed by, or maintained by T3 Tools, Inc. "T3 Code" and its logos are
> trademarks of T3 Tools, Inc.; see [TRADEMARK.md](./TRADEMARK.md).

P3 Code runs the coding agents on your machine and gives them one fast interface: Claude Code,
Codex, Cursor, OpenCode, Grok Build, Antigravity, Kiro, Pi, Muse Code, fx, and any
[ACP](./docs/user/providers-acp.md) agent.

## Private by default

- **No telemetry.** No product analytics, usage statistics, crash reports, or traces are sent
  anywhere. `vp run check:no-telemetry` fails the build if any of it comes back.
- **No phone-home.** The model list ships with the app, prices for the Usage page and agent
  version checks are fetched only when you ask, and nothing points at T3's hosted services.
- **Agents are told to stay quiet too.** Agent CLIs start with `DO_NOT_TRACK=1` and their own
  telemetry opt-outs.
- **Separate from T3 Code.** P3 Code keeps its data in `~/.p3` with its own app identity, so it
  can sit next to an installed T3 Code without sharing a database.

[Network calls](./docs/user/network-calls.md) lists everything that can still leave your machine.

## Highlights

### Your AI subscriptions, presented like premium cards

The Usage page gives every provider account its own card, finished like a premium membership
card. Each one shows your plan, how much is left, and when every limit resets. Claude's 5-hour
and weekly windows sit side by side, and Codex shows the reset credits you have banked.

<p align="center">
  <img src="./assets/readme/limits-cards.png" width="880" alt="Codex and Claude subscription cards showing plan, usage left, and reset times" />
</p>

### A thinking-effort slider you can feel

Choosing how hard a model thinks is one drag instead of a dropdown. The slider offers the levels
the selected model supports, from Low up to Ultra, and its color deepens as you climb. Reaching
the top lands with a burst of rings, and the bolt beside it switches on fast mode, so the composer
pill reads like **6.2 Astra Ultra ⚡** at a glance.

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/readme/effort-slider-still.png" />
    <img src="./assets/readme/effort-slider.gif" width="560" alt="Dragging the thinking-effort slider from High to Ultra, then turning fast mode on and off" />
  </picture>
</p>

### A meteor shower while your agents work

The banner at the top of the sidebar comes alive whenever an agent is working. Meteors streak
across it, and the more threads are running at once, the faster and denser the shower falls.
When everything is done, the sky goes still, so a glance tells you whether anything is still
busy.

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/readme/meteor-shower-still.png" />
    <img src="./assets/readme/meteor-shower.gif" width="420" alt="Meteors streaking across the sidebar banner while an agent is working" />
  </picture>
</p>

## Install on macOS

[Download the latest DMG](https://github.com/vincent-design-for-me/p3code/releases/latest/download/P3-Code-arm64.dmg)
(Apple Silicon), open it, and drag **P3 Code** to Applications. The installer window shows its
version. Earlier versions are on [Releases](https://github.com/vincent-design-for-me/p3code/releases).

The app is not signed with an Apple Developer ID, so the first launch is blocked as unverified.
Click **Done**, then open **System Settings → Privacy & Security** and click **Open Anyway** next
to P3 Code. You only need to do this once.

Releases before 0.1.13 say the app "is damaged and can't be opened" instead. For those, clear the
download quarantine once, then open it as usual:

```sh
xattr -dr com.apple.quarantine "/Applications/P3 Code.app"
```

To update, click **Check for Updates** in **Settings > About**, or turn on **Check for updates
on launch** there. A newer version downloads as a DMG you drag over the old app, and macOS asks
you to **Open Anyway** once more for each new version.

## Build from source

```sh
curl -fsSL https://vite.plus | bash
vp i
vp run dev
```

See the [development runbook](./docs/operations/00_development.md#first-checkout) and the
[architecture overview](./docs/internals/01_architecture.md).

## Staying in sync with upstream

P3 Code tracks T3 Code closely so upstream fixes keep flowing in. Changes here stay small and
local: telemetry is removed outright, and the brand lives in a few central places.

```sh
git remote add upstream https://github.com/pingdotgg/t3code.git   # once
git fetch upstream && git merge upstream/main
vp run check:no-telemetry
```

## License

The source code is licensed under the [MIT License](./LICENSE), which keeps the original
copyright notice of T3 Tools, Inc.
