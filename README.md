# @uink/ui

Shared UI package for **UINK Tools** (`uink-brand-tokens`, `uink-brand-persona`, `uink-map2`, and other `uink-*` apps).

This repo (`uink-kit`) is the source of truth, published to npm as `@uink/ui` on version tags (`v*`).

## What’s inside

- `tokens.css` — HSL brand/neutral tokens + shadcn semantic bridge + elevation
- `tailwind-preset` — Tailwind theme extension + `tailwindcss-animate`
- Primitives: `Button`, `Card`, `Tooltip`, `Separator`, `SegmentedControl`, `Slider`, `Label`, `DropdownFilter`, `LanguageSelector`, `Dialog` (+ sub-parts), `OnboardingDialog`, `ShowMoreText`
- `cn()` helper

## Surfaces

Both themes use a **darker canvas + lighter cards** elevation:

| Token / class | Role |
|---------------|------|
| `--background` / `bg-background` | Page / panel canvas (recessed) |
| `--card` / `bg-card` | Lifted fill |
| `.uink-shell` | Dark rounded panel: canvas fill + edge + glow |
| `.uink-card` / `<Card>` | Light card on a shell: fill + edge + glow |
| `bg-background` inside a card | Sunken wells (inputs, dropzones) |
| `shadow-solid` / `.uink-solid` / `--solid-glow` | Raised filled buttons (brand / blue / destructive) |

`shadow-card` maps to `--shadow-card` if you need the glow without the full `.uink-card` chrome.

## Consumer setup (Vite + React + Tailwind)

```bash
npm install @uink/ui
# To pull a newer release later:
npm update @uink/ui
```

```js
// tailwind.config.js
const uinkPreset = require("@uink/ui/tailwind-preset");

module.exports = {
  presets: [uinkPreset],
  content: [
    "./index.html",
    "./src/**/*.{js,jsx,ts,tsx}",
    "./node_modules/@uink/ui/src/**/*.{js,jsx,ts,tsx}",
  ],
};
```

```css
/* global.css */
@import "@uink/ui/tokens.css";
@tailwind base;
@tailwind components;
@tailwind utilities;
```

```tsx
import { Button, Card, DropdownFilter, LanguageSelector, TooltipProvider } from "@uink/ui";
```

Ensure Vite can transpile the linked package (default for `file:` installs). Theme: set `data-theme` and `.dark` on `<html>`.

## UI kit sheet

A living catalog lives in `gallery/`. It imports primitives from `src/` and reads token names from `tokens.css` at runtime, so edits to styles or components update the page (Vite HMR locally; Netlify rebuild on `main`).

```bash
npm run gallery          # http://localhost:5177
npm run gallery:build
```

## Dialog ownership

`uink-kit` is the single source of truth for **dialog chrome** — overlay, surface, motion, close button. Apps are the source of truth for **dialog content** — copy, assets, analytics, and completion handlers.

| Component | Use when |
|-----------|----------|
| `Dialog` + sub-parts | Any ad-hoc modal: confirmations, prompt viewers, info panels |
| `OnboardingDialog` | Multi-step welcome flows with hero image, floating close, overlay dismiss, two-line description clamp, and skip/complete actions |
| `ShowMoreText` | Two-line clamp with show more / show less for long string copy |

See [`docs/dialog-migration.md`](docs/dialog-migration.md) for drop-in migration snippets for each app.

## Language chrome

`LanguageSelector` is the shared EN/ES control used in `uink-map2` and `uink-brand-persona` (same two languages for `uink-brand-tokens`). The kit owns the trigger, menu, and browser-language heuristic; the app owns dictionaries and any persistence.

```tsx
import { LanguageSelector, detectBrowserLang, type UiLang } from "@uink/ui";

const [lang, setLang] = useState<UiLang>(detectBrowserLang);
<LanguageSelector value={lang} onValueChange={setLang} />
```

## Publishing a release

Releases publish automatically to npm via `.github/workflows/publish.yml` whenever a `v*` tag is pushed (requires an `NPM_TOKEN` repository secret with publish access to `@uink/ui`).

```bash
npm version patch   # or minor / major (updates package.json + lockfile + git tag)
git push --follow-tags
```

## Out of scope

Product logic, Gemini, ReactFlow map chrome, Internet es Cool editorial system.
