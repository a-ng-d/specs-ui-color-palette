# Feature — Palette embed (Web App)

- **Status**: In progress — v1 implemented on branch `feat/palette-embed` (web app, UI lib, website), not merged or deployed yet; Tolgee keys created
- **Package(s) concerned**: `web-ui-color-palette` (route, data resolution, feature flags, framing headers, two-message bridge), `ui-ui-color-palette` (`ViewPalette` service, share menu with `EMBED_LINK`), `website-ui-color-palette` (home hero)
- **Related spec**: [Sharing links](sharing-links.md) (payload and `?data` transport reused by the CTA), [Web App](../03-platform-bridges/web-app.md), [Preview](preview.md)

## Problem

There is no lightweight way to show a palette outside the app. The corporate home hero iframes the **whole** web app (`/palettes/<id>?embed=1`): sidebar, auth, consent banner, Mixpanel, and — worst — every visitor gets the palette written into their IndexedDB as if they had created it. Nothing protects the app from being framed by third parties either. Sharing a palette on a blog, a doc or a design-system site means a screenshot.

## User flow

1. Someone pastes `<iframe src="https://app.ui-color-palette.com/embed/<id>">` (or `/embed/random`, or `/embed?data=…`) into a page.
2. The visitor sees the palette's colors, can toggle WCAG / APCA scores and switch theme. Nothing else, nothing Pro.
3. The visitor clicks **Create from this palette** → a new tab opens the app on a fresh local copy of that palette, ready to edit.

## Rules

- **Sources** — all held in memory; the embed never writes IndexedDB, never starts the bridge, never opens an auth session:
  | URL | Source | Access |
  |---|---|---|
  | `/embed/:id` | Supabase `palettesDbViewName` row | Only rows with `is_shared = true`. No owner check: the iframe is anonymous. Private or missing → "unavailable" state. |
  | `/embed?data=<json>` | `SharedPaletteData`, same payload as a share link | Public by design, like data-bearing share links. |
  | `/embed/random` | Generated client-side with the same recipe as `/start` | New palette on every load. |
- **Read-only**: `Preview` rendered in `INSPECT` mode with the embed feature set (see Implementation notes). Hidden: lock source colors, color space, add color, presets/stops, source jump, score filters. Kept: theme switch (local store update only), WCAG / APCA score toggles. The UI lib has no embed-specific prop.
- **Nothing Pro is shown**: the embed config marks score filters, score intervals, vision simulation modes, actions, export, publication and edit as **inactive** (hidden, not badged). Plan is forced to free.
- **CTA**: opens `/palettes/<new uid>?data=<json>&ref=embed` in a new tab (`target="_blank"`). The id is drawn on each click, so it is always fresh: "create from" duplicates, it never jumps to or collides with an existing local copy. Opening the link is subject to the free `LOCAL_PALETTES` limit, like `/start`.
- **Theme**: `?theme=light|dark|system` sets the initial theme (not persisted); parent may send `{ type: 'UICP_SET_THEME', theme }` by `postMessage`.
- **Framing**: `/embed/*` responds with `Content-Security-Policy: frame-ancestors *`. Every other route responds with `frame-ancestors 'self' https://ui-color-palette.com https://*.netlify.app http://localhost:*`.
- **Tracking**: none inside the embed (third-party context, no consent). The app tracks `CREATE_PALETTE` with `source: 'EMBED'` when a `?data` link carries `ref=embed`.

## Acceptance criteria

- [ ] Given `/embed/<id>` of a published + shared palette, when loaded in an iframe on any origin, then the palette renders and no `web-ui-color-palette` IndexedDB database is created.
- [x] Given `/embed/<id>` of a private or unknown palette, when loaded, then an "unavailable" message is shown.
- [x] Given `/embed/random`, when reloaded, then a different palette is shown each time.
- [x] Given any embed, when looking at the controls, then only theme switch and WCAG / APCA toggles are present — no filter, interval, color space, lock, add or Pro badge.
- [ ] Given any embed, when clicking **Create from this palette** twice, then two distinct local palettes are created in the app, without error.
- [ ] Given a free user at the local palette limit, when opening a CTA link, then no palette is created and the limit is surfaced.
- [ ] Given the parent posts `UICP_SET_THEME`, when received, then the embed switches theme.
- [x] Given a palette open in the web app, when clicking "Copy embed link", then an `/embed/<id>` link (published and shared) or `/embed?data=` link (otherwise) is copied, and opening it shows that palette.
- [ ] Given a design-tool plugin, when a palette is open, then no "Copy embed link" button is shown.
- [x] Given `/palettes/local`, when requested, then the response forbids framing by origins outside the allowlist.

## Out of scope

- Editing inside the embed, exporting, publishing.
- Copying an `<iframe>` HTML snippet (only the link is copied for now).
- Auto-height (`UICP_EMBED_READY` / `UICP_EMBED_RESIZE`), `mode=`, `scores=`, `lang=` params (v1.1).
- Server-side palette fetch / SSR of palette data, oEmbed (v2).
- A dedicated `embed.` subdomain (can later be a Cloudflare route alias to the same Worker).

## Implementation notes

- **Web App** (thin): `App.tsx` branches above `WebBridgeProvider`. `/embed*` renders `EmbedApp`: Tolgee, `ConfigProvider` with the embed config, `ThemeProvider`, then the lib's `ViewPalette` inside `#app > main`. `src/embed/` holds 3 files: `EmbedApp.tsx` (shell, `?theme=` / `UICP_SET_THEME`, and a two-message bridge), `embedSource.ts` (resolves random / `?data` / id, shared-only), `embedConfig.ts` (feature flags). Supabase fetch + row mapping is shared with `resolvePaletteFromUrl`; random generation is shared with `/start`. Framing headers come from `src/frameAncestors.ts`, used by both `src/worker.ts` and `server.ts`.
- **UI lib**: `ViewPalette` service (`src/ui/services/ViewPalette.tsx`): header bar (name, creator, "Made with", "Create from this palette"), `Preview` in `INSPECT` mode for an anonymous free visitor, theme switch on the stores only, loading and unavailable states. Props: `status` (`LOADING` | `READY` | `UNAVAILABLE`) and `palette` (`base`, `themes`, `meta`). It sends `CREATE_FROM_PALETTE { data }` and `OPEN_IN_BROWSER { url }`; the host handles both. Store loading is shared with `ManagePalette.onLoadPalette` (`utils/toPaletteStore.ts`). No embed-specific prop elsewhere: what shows is set by the host's flags (`src/embed/embedConfig.ts`, built with `doSpecificMode`, nothing marked Pro). The score-filter menu is gated on `PREVIEW_FILTER_PASS || PREVIEW_FILTER_FAIL`.
- **Share menu**: on the web, "Copy palette link" and "Copy embed link" are two entries of one icon menu (`#share-palette`, link icon, helper `actions.sharePalette`) in the palette actions bar, shown when `SHARE_LINK` or `EMBED_LINK` is active. "Copy embed link" is the `EMBED_LINK` action (web editor only, like `SHARE_LINK`) → message `COPY_EMBED_LINK { id }` → web bridge `copyEmbedLink`. A published and shared palette gives `/embed/<id>` (follows later publications); any other gives `/embed?data=<json>` (snapshot).
- **Platforms**: web only. Figma, Penpot, Sketch, Framer are unaffected.
- **Corporate site**: home hero iframes `/embed/random`; the no-JS fallback links to `/start`.

## Locales

| Text | Where | Tolgee key | Status |
| --- | --- | --- | --- |
| "Create from this palette" | Embed header CTA | `view.createFromPalette` | Created in Tolgee (2026-12-02), all 7 languages, mirrored in the lib locale files |
| "This palette is not available." | Embed unavailable state | `view.unavailable` | Created in Tolgee (2026-12-02), all 7 languages, mirrored in the lib locale files |
| "Made with UI Color Palette" | Embed header link | `view.madeWith` | Created in Tolgee (2026-12-02), all 7 languages, mirrored in the lib locale files |
| "Copy embed link" | Share menu entry (web) | `actions.copyEmbedLink` | Created in Tolgee (2026-12-02), all 7 languages, mirrored in the lib locale files |
| "Share palette" | Share menu helper (web) | `actions.sharePalette` | Created in Tolgee (2026-12-02), all 7 languages, mirrored in the lib locale files |

## See also

- [Sharing links](sharing-links.md) — the `?data` transport reused by the CTA
- [Web App](../03-platform-bridges/web-app.md)
- [Preview](preview.md)

## History

| Date | Change |
| ---- | ------ |
| 2026-12-02 | Status → In progress: v1 implemented on `feat/palette-embed`, awaiting merge and deploy. Package line updated (`ViewPalette`, share menu). Criteria checked where verified in a browser or with `curl`; the others still need a manual pass (shared id in a foreign iframe, local palette limit, `UICP_SET_THEME`, plugin check). |
| 2026-12-02 | `actions.copyEmbedLink`, `actions.sharePalette`, `view.createFromPalette`, `view.madeWith`, `view.unavailable` created in Tolgee for all 7 languages. |
| 2026-12-01 | "Copy palette link" and "Copy embed link" grouped in one share menu with a `actions.sharePalette` helper. |
| 2026-11-27 | Embed view moved into the UI lib as `ViewPalette`; the web keeps the route, data resolution, flags and a two-message bridge. Score indicators no longer inherit the embed's text color. |
| 2026-11-27 | `isReadOnly` removed from the UI lib: the embed relies on feature flags only. "Copy embed link" action added (`EMBED_LINK`, `COPY_EMBED_LINK`). CTA id drawn per click. |
| 2026-11-26 | Created as Accepted from the requester's go on the embed plan; v1 implementation started. |
