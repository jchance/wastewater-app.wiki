# Offline and PWA

How the guide keeps working in a wet well with no signal.
**Source:** `integrations/service-worker.mjs` (65 lines) · `integrations/sw-template.js` · `public/manifest.webmanifest` · `src/components/override-components/Head.astro`
Written against app commit `7106fd0`.

## The requirement

The people this site is for are standing next to a wet well, in a basement, or down a manhole. **Signal is the thing you cannot assume.** Offline is not a progressive enhancement here; it is the point.

So the target was: install it once on a phone, then have every page, every calculator, and every formula work with the radio off.

## Build-time precaching

The service worker is **generated from the real build output**, not hand-maintained. A custom Astro integration hooks `astro:build:done`, walks `dist/`, and writes `sw.js` with the actual file list embedded.

```js
const SKIP = [/^sitemap/, /\.map$/, /^CNAME$/, /^sitepins-manifest\.json$/];
```

Those four are skipped because none of them is worth carrying offline — a sitemap is for crawlers, source maps are for debugging, `CNAME` is a Pages artifact, and the sitepins manifest is editor metadata. `sw.js` excludes itself.

Paths are then normalized to the URLs a browser will actually request: `index.html` → `/`, and `foo/index.html` → `/foo/`. Caching `dist/calculators/index.html` by its file path would mean the cache never matches the request.

### Cache versioning

```js
const version = createHash("sha256").update(urls.join("\n")).digest("hex").slice(0, 12);
```

**The cache name embeds a hash of the URL list**, so any deploy that adds, removes or renames a file produces a new cache, and the old one is deleted on activate. No manual version bumping, and no stale cache surviving a deploy.

The last local build reported **84 URLs precached.**

> [!NOTE]
> The hash covers the **list of URLs**, not file contents. Astro hashes content into `_astro/` filenames, so a content change normally changes a filename and therefore the list. A page whose HTML changes without any asset filename changing would not bump the cache version — but that case is covered anyway by the network-first strategy for pages, below.

## Install: one at a time, on purpose

```js
await Promise.all(
  PRECACHE.map((url) => cache.add(new Request(url, { cache: "reload" })).catch(() => {}))
);
```

The source comment states the reasoning: *"cache.addAll() rejects the whole batch if any single request fails, which would leave the operator with no offline copy."*

`addAll` is the obvious call and it is the wrong one here. One flaky request over a weak connection and the operator gets **nothing**. Individual `cache.add` calls with a swallowed rejection mean a bad fetch costs one URL, not the whole guide. `cache: "reload"` bypasses the HTTP cache so precaching stores fresh copies rather than whatever was sitting in the browser cache.

## Two fetch strategies

| Request | Strategy | Why |
| --- | --- | --- |
| `/_astro/*`, `/pagefind/*` | **cache-first** | Hashed filenames — contents can never change, so hitting the network is pure waste. The source says it plainly: *"cache wins and saves the radio."* |
| everything else | **network-first, cache fallback** | A fresh deploy should be picked up; a dead spot should not break the page. |

Non-GET requests and cross-origin requests are passed through untouched.

The fallback chain on a failed fetch is three deep:

1. `caches.match(request)` — the exact request
2. `caches.match(pathname)` — the path alone, which recovers a hit when a query string or fragment is attached
3. if it is a navigation, `/offline/` — a real content page in the site, rendered in the normal theme

Only if all three miss does it throw.

## Updates without interrupting work

Registration lives in `Head.astro`, so it runs on **every page, not just after install** — the source comment: *"Registered on every page so the guide keeps working after the operator walks into a dead spot, whether or not they installed it."* Visiting the site once is enough to get an offline copy.

When a new build is found, the page messages `skip-waiting` to the installing worker so it activates instead of waiting for every tab to close. But:

> *"never reload out from under someone who is mid-calculation. The next navigation gets it."*

**No automatic reload.** The new worker takes over, and the operator sees the new version on their next navigation. Reloading a page out from under somebody halfway through a dosage calculation would be a worse bug than running a build that is ten minutes old.

## The web app manifest

```json
{
  "name": "Wastewater Field Guide",
  "short_name": "Field Guide",
  "description": "Operator math, formulas and calculators for wastewater treatment. Works with no signal.",
  "start_url": "/",
  "scope": "/",
  "display": "standalone",
  "orientation": "any",
  "background_color": "#121e24",
  "theme_color": "#16847d"
}
```

- **`display: standalone`** — no browser chrome once installed. On a phone held in one hand next to a running pump, the address bar is wasted vertical space.
- **`orientation: any`** — never lock rotation. The device is in whatever position the work requires.
- **`background_color: #121e24`** is `--fg-canvas` from the dark theme, so the splash screen matches the app instead of flashing white.
- **Three icons**, including a dedicated `maskable` 512 — without a maskable variant, Android crops the icon into its platform shape and clips the artwork.
- **Shortcuts** to `/calculators/chemical-dosage/` and `/operator-reference/formulas/` — long-press the installed icon and jump straight to the two most-used destinations.

## Verified, not assumed

Offline behavior is the kind of claim that is easy to assert and easy to get wrong, so it was tested on a real device rather than in DevTools alone:

> Installed on iPhone as a web app → closed the app → put the phone in **airplane mode** → opened the app → ran a calculator and the results changed with the inputs; formula filters and calculator tab switching both worked.

That exercises the parts that matter: cached navigation, cached assets, and the client-side JavaScript that makes the calculators interactive.

## Related pages

- [Calculator Architecture](Calculator-Architecture) — why the calculators run entirely client-side
- [Design System](Design-System) — the tokens the manifest colors come from
