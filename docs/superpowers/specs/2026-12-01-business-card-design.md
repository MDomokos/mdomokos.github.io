# mdomokos.github.io: digital business card

## Intent

Replace the untouched 2022 Chirpy blog template with a one-page digital business card: who mdomokos is, the kind of apps they build, their view on data and open source, and links to their main projects and martondomokos.com. Keep the repo and its history (first commit 2022-07-30) so its age stays visible.

## Goals

- One page: avatar, name, tagline, a short philosophy line, then project cards.
- Cards in two columns on desktop and one on mobile, each with icon, name and one line.
- A link to martondomokos.com.
- Every claim on the page is true for every app it covers.

## Non-goals

- Blog, posts, tags, search, analytics, dark-mode toggle, build step.
- GitHub profile README (the `MDomokos/MDomokos` repo). Possible later, separate.

## Anti-goals

- Requests to any server other than mdomokos.github.io (no CDN fonts, no hotlinked images).
- Claims the apps don't back up (for example "your data never leaves your device": Maybe Rain sends the city to Open-Meteo).

## Content

**Name:** mdomokos

**Tagline:** Designer first. I solve problems with interfaces you don't have to guess at, in apps that keep your data private and yours.

**Philosophy:**
> Devices wear out. Apps are replaced. Your data should live on.
> [File over app](https://stephango.com/file-over-app): what you make is a plain file you can open anywhere. No account, no tracking, and every app is open source, so you can read exactly what it does.

**Cards** (in this order):

| App | Line | Link | Icon source |
|---|---|---|---|
| BrewCV | Write your career down once. For each job, pick the wordings that fit. | https://mdomokos.github.io/brewcv/ | `brewcv/icons/icon.svg` |
| Maybe Rain | Will it rain, and when? A week of weather at a glance. | https://mdomokos.github.io/maybe-rain/ | `maybe-rain/icons/icon-192.*.png` |
| Plane Text | Turns a photo into plain text you can send over in-flight wifi. | https://mdomokos.github.io/plane-text/ | `plane-text/app/icon-192.png` |
| Lilac Camera | Sony's camera app for the Xperia XZ1 Compact, rebuilt for custom ROMs, with multi-frame processing. | https://lilaccamera.github.io/ | `PhotonCamera/guide/images/lilac-icon.svg` |

Each card links to the app or its guide. A small "source" link to the repo is the builder's call.

**Avatar:** a copy of https://avatars.githubusercontent.com/u/39446187, stored in the repo.

**Footer links:** martondomokos.com, github.com/MDomokos.

## Claim check (done 2026-12-01)

- Open source: BrewCV, Maybe Rain and Plane Text are AGPL-3.0. Lilac is Apache-2.0.
- No tracking: BrewCV and Maybe Rain state it in their READMEs. Lilac has no analytics or crash-reporting libraries in its build files or Java/Kotlin code. Plane Text has no runtime dependencies. Not checked: Plane Text's code for network calls, Lilac's native C++.
- Plain files: BrewCV (JSON Resume), Plane Text (plain text), Lilac (JPEG, DNG). Maybe Rain stores nothing the user makes.

## Approaches

1. **One static `index.html` with inline CSS, plus copied images (chosen).** No build, nothing to maintain, no outside requests. GitHub Pages already serves `main` as plain files (`.nojekyll` is present), so no settings change.
2. **Keep Jekyll / Chirpy and restyle it.** Rejected: a theme, a submodule and a Ruby workflow for one page.
3. **Another static site generator.** Rejected: a build step is only worth it for many pages.

## Constraints

- Keep the existing git history. Delete the old files in a normal new commit, without rewriting history.
- Remove everything from Chirpy: `_config.yml`, `_data`, `_plugins`, `_posts`, `_tabs`, `assets/lib` submodule and `.gitmodules`, `Gemfile*`, `tools`, `.github/workflows`, `testindex.html`, the Chirpy README and LICENSE. Keep `.nojekyll`.
- Existing project sites (`/maybe-rain/`, `/plane-text/`, `/brewcv/`) come from their own repos and are unaffected.
- Accessible: alt text on every image, readable contrast, works without JavaScript.

## Left to the builder

Visual style (colours, type, spacing) within the voice of the copy: plain, quiet, no decoration for its own sake. System fonts. A new short README for the repo.
