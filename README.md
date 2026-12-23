<div align="center">
  <img src="static/ogImage.png" alt="Svelte Audio UI" width="100%" />
  <br />
  <br />

  <p>A set of accessible, composable audio UI components for Svelte.<br/>Built on top of shadcn-svelte. Copy, paste, and own.</p>

  <p>
    <a href="https://svelte-audio-ui.vercel.app/docs">Docs</a> ·
    <a href="https://svelte-audio-ui.vercel.app/particles">Particles</a> ·
    <a href="https://github.com/ddtamn/svelte-audio-ui/issues">Issues</a>
  </p>

  <img src="https://img.shields.io/github/license/ddtamn/svelte-audio-ui?color=orange&style=flat-square" alt="License" />
  <img src="https://img.shields.io/github/stars/ddtamn/svelte-audio-ui?color=orange&style=flat-square" alt="Stars" />
  <img src="https://img.shields.io/badge/Svelte-5-ff3e00?style=flat-square&logo=svelte&logoColor=white" alt="Svelte 5" />
  <img src="https://img.shields.io/badge/SvelteKit-app-ff3e00?style=flat-square&logo=svelte&logoColor=white" alt="SvelteKit" />
  <img src="https://img.shields.io/badge/TypeScript-ready-3178c6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/shadcn--svelte-compatible-black?style=flat-square" alt="shadcn-svelte" />
  <img src="https://img.shields.io/badge/copy--paste-friendly-success?style=flat-square" alt="Copy Paste Friendly" />
  <img src="https://img.shields.io/badge/AI-ready-8A2BE2?style=flat-square" alt="AI Ready" />
</div>

---

## About the project

**Svelte Audio UI** is a collection of audio-focused UI components that you install via the [shadcn-svelte](https://shadcn-svelte.com) CLI. No npm package — you own the code.

The project provides a starting point for building audio players, playback queues, and interactive audio controls in Svelte 5 applications. Components are distributed as source code through a public registry, so developers can adapt their appearance and behavior to their own applications.

Components include: `AudioPlayer`, `AudioQueue`, `AudioTrack`, `AudioProvider`, `Knob`, `Fader`, `Slider`, `XYPad`, `SortableList`, and more.

## Quick Start

Make sure you have [shadcn-svelte](https://shadcn-svelte.com/docs/installation) initialized, then:

```sh
npx shadcn-svelte@latest add https://svelte-audio-ui.vercel.app/r/player.json
```

Add `AudioProvider` to your root layout:

```svelte
<script lang="ts">
  import { AudioProvider } from "$lib/components/ui/audio/provider/index.js";
  let { children } = $props();
</script>

<AudioProvider>{@render children()}</AudioProvider>
```

Use a component:

```svelte
<script lang="ts">
  import * as AudioPlayer from "$lib/components/ui/audio/player/index.js";
</script>

<AudioPlayer.Root>
  <AudioPlayer.ControlBar>
    <AudioPlayer.Play />
    <AudioPlayer.SeekBar />
    <AudioPlayer.Volume />
  </AudioPlayer.ControlBar>
</AudioPlayer.Root>
```

## Tech Stack

- Svelte 5 + SvelteKit
- TypeScript
- Tailwind CSS v4
- bits-ui · shadcn-svelte · svelte-dnd-action

## Maintainer

Svelte Audio UI is maintained by **Didit Amin ([@ddtamn](https://github.com/ddtamn))**, an independent product engineer. Didit maintains the Svelte implementation, component registry, and documentation.

- [Personal website](https://ddtamn.web.id/)
- [Repository code ownership](./.github/CODEOWNERS)
- [Commit history](https://github.com/ddtamn/svelte-audio-ui/commits/main/)

## Contributing and maintenance

Contributions are welcome. See [CONTRIBUTING.md](./CONTRIBUTING.md) for setup, coding conventions, and the pull request process.

Areas where contributors can help include:

- Investigating reported interaction bugs, such as [text selection while dragging the Knob in Safari](https://github.com/ddtamn/svelte-audio-ui/issues/81).
- Improving keyboard, pointer, and touch interactions and accessibility across browsers.
- Checking component compatibility with Svelte and shadcn-svelte updates.
- Improving registry installation examples and documentation.

See the [open issues](https://github.com/ddtamn/svelte-audio-ui/issues) for current reports and the [security policy](./SECURITY.md) for responsible vulnerability reporting.

## Acknowledgements

Inspired by and partially adapted from [audio-ui](https://audio-ui.xyz), a composable audio UI system for React.

This project adapts the original headless and provider-based architecture for Svelte. The XY pad includes small utility logic adapted from `@audio-ui/utils`; attribution and the upstream MIT notice are in [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md).

If you're working with React, check out the original project:
[audio-ui](https://audio-ui.xyz)

## License

[MIT](./LICENSE) © [ddtamn](https://github.com/ddtamn)
