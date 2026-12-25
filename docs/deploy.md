# Deploying Keystroke

Build the gadget locally with `npm ci` and `npm run build`. The generated files
are in `dist/`:

| File | Wiki page |
|---|---|
| `TACP.js` | `MediaWiki:Gadget-TACP.js` |
| `TACP.css` | `MediaWiki:Gadget-TACP.css` |
| `TACP-core.js` | `MediaWiki:Gadget-TACP-core.js` |
| `TACP-core.css` | `MediaWiki:Gadget-TACP-core.css` |
| `TACP-config.json` | `MediaWiki:Gadget-TACP-config.json`, **only if it does not exist yet** |
| `Gadgets-definition.txt` | Lines to add to `MediaWiki:Gadgets-definition` |
| `Gadgets-TACP.json`, `Gadgets-TACP-core.json` | `MediaWiki:Gadgets/TACP.json`, `MediaWiki:Gadgets/TACP-core.json`, for wikis using JSON definitions instead |
| `Gadget-TACP.wiki`, `Gadget-TACP.<lang>.wiki` | Preferences description, **only if missing** (see below) |
| `deploy.json` | Manifest for automated wiki deploy tooling |
| `TACP-cdn.js`, `TACP-cdn-core.js`, `TACP-cdn-core.css`, `TACP-cdn-core.rtl.css` | None: served from jsDelivr (see [Loading from jsDelivr](#loading-from-jsdelivr)) |

Each built file starts with a line naming the version and commit, so a wiki's
running version can be read from the page itself.

## Rules

- **Never overwrite `MediaWiki:Gadget-TACP-config.json`.** It belongs to the wiki.
  Create it from `dist/TACP-config.json` only when it is missing.
- Edit summaries include the version and commit, e.g.
  `Keystroke v0.1.0 (abc1234)`.

## Description in preferences

Gadgets shows the message `MediaWiki:Gadget-TACP` as Keystroke's line in
*Special:Preferences → Gadgets*. The build generates these description pages;
they should be created only when missing so a wiki's own edits are never
overwritten.

| File | Wiki page |
|---|---|
| `Gadget-TACP.en.wiki`, `Gadget-TACP.vi.wiki` | `MediaWiki:Gadget-TACP/en`, `/vi`: the text, from `i18n/description/` |
| `Gadget-TACP.wiki` | `MediaWiki:Gadget-TACP`: `{{MediaWiki:Gadget-TACP/{{CONTENTLANGUAGE}}}}` |

MediaWiki uses the base page for users whose language is the wiki's content
language, so the base page shows the subpage for that language; other users get
their language's subpage, or English. On a wiki whose content language has no
subpage yet, the base page shows a red link: create that subpage, or replace
the base page with text.

## Recommended bot setup

Keystroke does not run a central deployer and never holds credentials for anyone's
wiki. Each wiki deploys with its own bot:

1. A dedicated bot account, not a human account.
2. A BotPassword limited to the grants needed to edit sitewide CSS/JS
   ("Edit sitewide and user CSS/JS" plus "Edit existing pages" and "Create pages").
3. Interface-admin rights granted to that bot only.
4. The bot uses the generated files in `dist/` to write the four built files
   (and the config page only if missing).

## Manual deployment

For wikis without a bot, an interface administrator copies the four built files
onto their pages, creates the config page if missing, and adds the gadget
definitions. The gadget definitions need the Gadgets extension; JSON config pages
need their content model to be JSON (the default for `.json` pages in the
MediaWiki namespace).

## Loading from jsDelivr

A wiki can load Keystroke from jsDelivr instead of installing the gadget. The
`CDN` workflow publishes the built files to the `cdn` branch whenever `main`
changes and can also be run manually from GitHub Actions:

```js
// MediaWiki:Common.js (whole wiki), or Special:MyPage/common.js (yourself)
window.tacpConfig = {}; // optional settings, same keys as Gadget-TACP-config.json
mw.loader.load( 'https://cdn.jsdelivr.net/gh/4wiki/cmd@cdn/TACP-cdn.js' );
```

Or as a gadget of one line: put the `mw.loader.load` line in
`MediaWiki:Gadget-TACP.js` and define it without dependencies, e.g.
`* Keystroke[ResourceLoader|default]|TACP.js`.

- **Pinned commit (`@<commit>`)**: Pin the commit SHA printed in the CDN workflow
  run. A
  commit's files never change, so nothing reaches the wiki until someone edits
  that line. To update, replace the commit.
- **Latest build (`@cdn`)**: Loads the most recently published build from `main`.
  The workflow purges jsDelivr's cache after updating the branch.
- If a jsDelivr purge fails, a new build can take up to 12 hours to arrive, and in
  the meantime the loader and core may come from different builds. Pinned
  commit URLs are immutable and can be used when a wiki needs a fixed version.
- `TACP-cdn.js` (about 3 KB gzipped) loads on every page. The core and its
  styles load from the same commit the first time the palette opens; the
  right-to-left stylesheet is chosen from the page's direction, since
  ResourceLoader does not flip files it does not serve.
- Settings come from `window.tacpConfig`, set before the line; there is no
  `MediaWiki:Gadget-TACP-config.json`. Message overrides go in its `messages`.
- The wiki needs MediaWiki 1.43 or later (see the README for the support
  floor), and its Content Security Policy must allow scripts and styles from
  `cdn.jsdelivr.net`. Readers' browsers fetch the files from jsDelivr, which
  sees their IP addresses; some wikis' policies ask for that to be disclosed.
- Where the gadget or another copy already runs, the CDN build does not start.
- To try Keystroke without installing anything, paste the `mw.loader.load` line into
  the browser console on any wiki page.

Official documentation pages:

- [Miraheze Developers Wiki — The Amazing Command Palette](https://dev.miraheze.org/wiki/The_Amazing_Command_Palette)
- [Vietnamese Wikipedia — Thành viên:Song Ngư/TACP](https://vi.wikipedia.org/wiki/Th%C3%A0nh_vi%C3%AAn:Song_Ng%C6%B0/TACP)

## Customizing

| To change | Edit |
| --- | --- |
| Settings | `MediaWiki:Gadget-TACP-config.json` (jsDelivr: `window.tacpConfig`) |
| Interface text | Its `messages` key, e.g. `{ "vi": { "tacp-placeholder": "…" } }`. `MediaWiki:Tacp-…` pages have no effect. |
| Look | `MediaWiki:Common.css`, a skin's CSS page or your own gadget, using only the classes listed in [api.md](api.md#css-classes) |
| Text excluded from "In page text" | `$wgExtractsRemoveClasses` in `LocalSettings.php`. TextExtracts does not send it to JavaScript, so also set `mw.config.set( 'wgExtractsRemoveClasses', … )` in `MediaWiki:Common.js` with the same list for Keystroke's own snippet filtering. |
| Modes and commands | `MediaWiki:Common.js` or your own gadget, through the `tacp.register` hook ([api.md](api.md)) |

Do not edit `MediaWiki:Gadget-TACP.js`, `Gadget-TACP.css`, `Gadget-TACP-core.js`
or `Gadget-TACP-core.css`: each build overwrites them. A wiki that loads Keystroke
from jsDelivr through its own gadget owns that gadget's pages, whatever its name.
