# BVYN website: Architecture & Technical Overview

| | |
|---|---|
| **Document owner** | _To confirm_ (website maintainer, Buona Vista Youth Network committee) |
| **Last reviewed** | 19 Nov 2026 |
| **Status** | Draft |

> This repository is **public**. Never put passwords, keys, personal contact details or private notes in this file. Day-to-day "how do I…" detail lives in [`HANDOVER.md`](HANDOVER.md); this document covers the architecture.

---

## 1. Purpose and ownership

| | |
|---|---|
| **What it does** | The public website of the Buona Vista Youth Network (BVYN). It describes the network, lists upcoming and past events, and shows a photo gallery and the committee. Committee members manage events, photos and committee details in a Google Sheet, without touching code. |
| **Who uses it** | Public visitors (residents, youths, partners); committee members, who edit the content in the Google Sheet. |
| **Service owner** | _To confirm_ (name, role) |
| **Backup maintainer** | _To confirm_ (name, role) |
| **Criticality** | Low. If it's down for a day, visitors can't see events or sign-up links; the committee can still promote events on Instagram and Telegram. No data is lost, because all content lives in the Google Sheet and in git. |
| **Production URL** | https://bvyouths.com (`bvyouths.github.io` redirects there). Currently in testing behind Cloudflare Access; see §5. |
| **Other environments** | None separate. During testing, GitHub Pages serves the `staging` branch at the production URL. A separate test subdomain is described in HANDOVER.md §7 but not set up. |
| **Source repository** | https://github.com/bvyouths/bvyouths.github.io |
| **Related documents** | [`HANDOVER.md`](HANDOVER.md) (sheet columns, common tasks, troubleshooting, decisions). There's no README, runbook or ADR folder. |

---

## 2. Architecture overview

A static site on GitHub Pages. Pages fetch their dynamic content from a Google Apps Script web app, which reads one Google Sheet and returns JSON. Images are hosted on Google Drive. There is no server or database of our own.

```mermaid
flowchart LR
    V[Visitor's browser] --> CF[Cloudflare<br/>DNS + Access sign-in<br/>while in testing]
    CF --> GH[GitHub Pages<br/>HTML / CSS / JS<br/>public once launched]
    V -- "fetch JSON (public)" --> AS[Google Apps Script<br/>web app: code.gs]
    AS -- "reads" --> GS[(Google Sheet<br/>events, past events,<br/>gallery, committee)]
    AS -- "5-min cache" --> CS[(Apps Script<br/>CacheService)]
    V -- "images (public)" --> GD[Google Drive<br/>thumbnails]
    V --> GF[Google Fonts]
    V --> EL[Elfsight<br/>Instagram widget<br/>home page only]
    V -. "links out" .-> EXT[go.gov.sg forms,<br/>Instagram, Telegram,<br/>event sign-up links]
    C[Committee editor] -- "Google sign-in" --> GS
```

**Request flow (step by step):**
1. A visitor opens a page, e.g. `/events`. Cloudflare resolves the domain. While Cloudflare Access is on, the visitor must sign in first.
2. GitHub Pages returns the static HTML. `script.js` fetches the shared header and footer (`partials/`) and inserts them.
3. The page's script (`events.js`, `gallery.js`, `committee.js`, `slideshow.js`, `page-photo.js`) calls the Apps Script URL, e.g. `…/exec?type=gallery`. This request goes straight to Google, not through Cloudflare.
4. Apps Script returns the cached JSON if it is under 5 minutes old (about 1–2 s). Otherwise it reads the sheet (about 7 s), caches the result, and returns it.
5. The browser builds the section. Gallery data is also saved in `localStorage`, so repeat visits show it straight away and update if it changed.
6. Images load directly from Google Drive thumbnail URLs, at a width close to the displayed size (`BVYN.sized()` in `api.js`).

**Components**

| Component | Responsibility | Where it runs |
|---|---|---|
| Static frontend (`*.html`, `static/`, `partials/`) | Pages, layout, styles; builds sections from JSON | GitHub Pages |
| `static/scripts/api.js` | API URL, fetch with one retry, browser-side caching, image sizing, shared UI helpers | Visitor's browser |
| Page scripts (`events.js`, `gallery.js`, `committee.js`, `slideshow.js`, `page-photo.js`, `script.js`) | Build each page's dynamic parts; menu; partial loading | Visitor's browser |
| Sheet API (`code.gs`) | Reads the Google Sheet, filters (hidden committee members, past dates), returns JSON, caches 5 min, creates missing tabs and columns | Google Apps Script, bound to the sheet. The repo copy is pasted in by hand. |
| Content store | Events, past events, gallery and committee rows | Google Sheet (Google Workspace / Drive) |
| Image hosting | Posters, gallery, committee and past-event photos | Google Drive (files shared "Anyone with the link") |
| Built-in fallback photos | Shown if the sheet or Drive is unavailable | `static/images/photos/` on GitHub Pages |
| Edge / access layer | DNS; sign-in gate during testing | Cloudflare (Zero Trust → Access → Applications) |
| Scheduled job | N/A: none exist. An "always-ready cache" trigger is planned (§8). | N/A |

---

## 3. Technology stack and dependencies

The site has **no build step, no package manager and no installed dependencies**. Everything that runs is either our own files or a service run by a vendor.

### 3.1 Runtime and platform

| Item | Value | Defined in | Update responsibility |
|---|---|---|---|
| Language / runtime (frontend) | Plain HTML, CSS, ES5-style JavaScript; runs in the visitor's browser | `*.html`, `static/` | Maintainer, when code changes |
| Language / runtime (API) | Google Apps Script, V8 runtime (JavaScript; `code.gs` uses `const`/`let`) | Apps Script project settings. No `appsscript.json` in the repo. | Google (managed) |
| Base image | N/A: no containers | N/A | N/A |
| Operating system | N/A: all hosting is managed by vendors | N/A | N/A |
| Hosting platform | GitHub Pages (static files); Google Apps Script (API); Cloudflare (DNS, Access) | Repo Settings → Pages; `CNAME` file; Apps Script → Deployments; Cloudflare dashboard | Vendors manage the platforms; maintainer manages the configuration |
| End-of-life date of runtime | None announced for GitHub Pages or Apps Script V8. Apps Script's older Rhino runtime is deprecated; we don't use it. | Vendor pages | Re-check at each 6-monthly review |

### 3.2 System packages installed in the image or host

N/A: there is no host or image of our own, so nothing is installed with apt, brew or similar.

For local preview only, `npx serve` (Node.js) is used as a web server (see §6). It isn't part of the deployed site.

### 3.3 Application libraries

No manifest or lockfile: there are no npm or Apps Script libraries. Third-party code and assets loaded at runtime:

| Library / asset | Version | Purpose |
|---|---|---|
| Elfsight platform script (`https://elfsightcdn.com/platform.js`) | **Unpinned**: always the vendor's latest | Instagram feed widget on the home page only. Runs third-party JavaScript on our page. |
| Google Fonts: Roboto, Montserrat, DM Mono | Served by Google; not pinned | Typography (`<link>` in each page's `<head>`) |
| Google Apps Script built-in services: `SpreadsheetApp`, `CacheService`, `ContentService` | Managed by Google | Reading the sheet, caching, returning JSON |

### 3.4 Software Bill of Materials (SBOM)

| | |
|---|---|
| **SBOM format** | N/A: no package dependencies to list |
| **How it's generated** | Manual. The full list of third-party code is the table in §3.3. Check it with `grep -rhoE 'https?://[a-zA-Z0-9.-]+' *.html partials static code.gs \| sort -u`. |
| **Where it's stored** | This document, §3.3 and §3.5 |
| **Vulnerability scan** | None. Little attack surface: no server code of our own, no dependencies. The Elfsight script is the main third-party risk (§5). |

### 3.5 External services and third-party integrations

| Service | Used for | Data shared | Auth method | Failure impact |
|---|---|---|---|---|
| GitHub Pages | Hosting the static site | Public site files | GitHub account access to the repo | Whole site down |
| Cloudflare | DNS for `bvyouths.com`; Access sign-in gate during testing | Visitor IP and request metadata; sign-in email of testers | Cloudflare account; Access policy | Site unreachable if DNS breaks; testers can't get in if Access misbehaves |
| Google Apps Script web app | JSON API over the sheet | Only rows meant for the site (hidden committee members are filtered out before sending) | Public URL, no key. Runs as the script owner, so the sheet itself stays private. | Events, gallery, committee, slideshow and page photos don't load. Pages show a "couldn't load" message, built-in photos stay, and the gallery uses the copy saved in the browser if there is one. |
| Google Sheet | Content store | Event details, photo links, committee names and roles | Google sign-in of committee editors | Same as the Apps Script row |
| Google Drive | Image hosting | Photos (shared "Anyone with the link") | Public link | Broken images: gallery items are removed, committee falls back to initials, posters fall back to a branded card |
| Google Fonts | Fonts | Visitor IP, sent to Google | None | Falls back to system fonts |
| Elfsight | Instagram feed widget (home page) | Visitor IP and browser data, sent to Elfsight | Widget ID in `index.html`; Elfsight account | Instagram section is empty; rest of the page is unaffected |
| go.gov.sg / FormSG | Interest form (link out from `/collaborate#join`) | Whatever visitors enter, on the form's own site | N/A (link only) | Join link broken |
| Instagram, Telegram | Social links | None (links only) | N/A | Links broken |

---

## 4. Data

| Data | Where it's stored | Sensitivity | Retention | Backed up? |
|---|---|---|---|---|
| Upcoming and past events (name, date, time, location, price, description, sign-up links) | Google Sheet | Public | Until the committee deletes the row. Past dates are hidden automatically. | Google Sheets version history (Google-managed) |
| Committee members (name, position, appointments, photo link, Show flag) | Google Sheet, `Committee` tab | Personal, shown publicly only when Show is ticked | Until the row is deleted | Google Sheets version history |
| Photos (gallery, posters, committee, past events), which may show identifiable people including children | Google Drive | Personal (images of people) | Until the file is deleted or unshared | Google Drive (trash keeps files 30 days); no separate backup |
| Built-in site photos (committee members; children at an event) | `static/images/photos/` in the public git repo | Personal (images of people) | Permanent in git history unless history is rewritten | Git, on GitHub and every clone |
| Cached API responses | Apps Script CacheService | Same as sheet data | 5 minutes | Not needed |
| Gallery list cache | Visitor's browser `localStorage` (`bvyn:type=gallery`) | Public | Until the visitor clears it | Not needed |

- **Personal data handled:** yes, committee names, roles and photos, and photos of event attendees, some of them children. The site collects **no** data from visitors itself: no forms, accounts, cookies or analytics of ours. The interest form is on go.gov.sg (FormSG), and the Instagram widget is Elfsight's. Photo consent for the built-in photos is an open item (HANDOVER.md §12).
- **Data that must never be logged or exposed:** details of committee members with Show unticked (filtered in `code.gs` so they never reach the browser); anything in sheet columns the site doesn't read; account credentials of any kind.
- **How to delete a person's data on request:**
  1. Delete or untick their row in the sheet (Committee: untick Show or delete the row; Gallery / events: delete the row).
  2. In the sheet, use Website → Refresh website now so the 5-minute cache is rebuilt (HANDOVER.md §4).
  3. Delete the Drive file or stop sharing it.
  4. If they appear in a built-in photo in `static/images/photos/`, replace the file. It remains in git history; removing it fully needs a history rewrite and force-push, which should be agreed first.
  5. Visitors' browsers may keep the old gallery list until their next visit refreshes it.

---

## 5. Security and access

| Topic | Details |
|---|---|
| **Authentication** | Visitors: none on the site itself. While in testing, Cloudflare Access requires sign-in for `bvyouths.com` and `www`. Editors: Google sign-in to the sheet and Apps Script; GitHub sign-in for the repo. |
| **Authorisation / roles** | Content editing: Google Sheet sharing settings. Code and deploys: write access to the GitHub repo. API deployment: owner or editors of the Apps Script project. DNS and Access: Cloudflare account members. There's no in-site role system. |
| **Public routes** | After launch (Access removed): every page (`/`, `/about`, `/events`, `/collaborate`, `/gallery`, `/committee`, `/404`) and the files under `static/` and `partials/`. `code.gs` and the `.md` documents are not published on the site (excluded in `_config.yml`), but they remain readable in the public GitHub repository. `/gallery` and `/committee` are `noindex`, which keeps them out of search results but doesn't restrict access. The Apps Script `/exec` URL and the Drive image links are **public now, even during testing**, because they aren't behind Cloudflare. |
| **Secrets and configuration** | No secrets in the code. Configuration: `API_URL` in `static/scripts/api.js` (public by design); `CACHE_SECONDS` and `CACHE_KEY` in `code.gs`; custom domain in `CNAME`; Elfsight widget ID in `index.html` (public by design). Account access (GitHub, Google, Cloudflare, Elfsight) is held by the committee and isn't recorded here. |
| **Secret rotation** | N/A: there are no keys or tokens. Review account access (GitHub collaborators, sheet sharing, Apps Script owner, Cloudflare members) at each committee handover. |
| **Network exposure** | GitHub Pages and the Apps Script URL are reachable by anyone. Cloudflare Access gates only the custom domain; `bvyouths.github.io` redirects to it. |
| **Input handled from untrusted sources** | The site accepts no visitor input. Sheet content is trusted-but-checked: page scripts insert text with `textContent` (no raw HTML), and links pass through `cleanLink()`, which allows only `http(s):` and `mailto:`. The `type` query parameter is matched against a fixed list in `code.gs`. |
| **Known security limitations** | (1) The Elfsight script is third-party JavaScript loaded unpinned on the home page; a compromise there would run on our page. (2) Anyone with edit access to the sheet controls what the site shows, including link targets. (3) The API is public and has no rate limit beyond Google's quotas (§7). (4) The repo is public, including photos of people in git history. |

---

## 6. Build, deploy and rollback

| | |
|---|---|
| **Branching model** | `staging` for all work; `main` for production, updated by pull request. GitHub Pages is currently serving `staging` for testing; switch it back to `main` at launch (repo Settings → Pages). `kenneth` is an old merged branch. |
| **How a release happens** | **Site:** push to the branch GitHub Pages serves; it redeploys in about 1–2 minutes. Normal flow: commit to `staging`, open a PR `staging → main`, merge. **API:** paste `code.gs` into the sheet's Apps Script editor → Deploy → Manage deployments → ✏️ Edit → Version: New version → Deploy. Don't choose "New deployment": that changes the URL and `API_URL` would need updating. |
| **Who can deploy** | Site: anyone with write access to the GitHub repo. API: owner or editors of the Apps Script project. _Names to confirm._ |
| **Build steps** | None: static files. |
| **Rollback procedure** | **Site:** `git revert <commit>` on the served branch and push (or revert the PR on GitHub). **API:** Apps Script → Deploy → Manage deployments → ✏️ Edit → choose the previous version number → Deploy. The URL stays the same. Then use Website → Refresh website now in the sheet so the cache doesn't serve the bad version. |
| **Environments and differences** | One environment. During testing, `staging` is served at the production URL behind Cloudflare Access. The Apps Script API and the sheet are shared by every branch and local copy, so an API change affects everyone at once. |
| **Local development setup** | Node.js (any current LTS) for the preview server. From the repo root run `npx serve -l 4000`, then open http://localhost:4000. A server is required because partials are fetched and links have no `.html`; `python3 -m http.server` breaks the `/events`-style links. Local pages use the live API and sheet. |
| **Testing** | No automated tests or CI. Check changes by hand in the browser at phone, tablet and laptop widths. `code.gs` has been tested in Node with stand-ins for Google's services, but that harness isn't in the repo. Not covered: cross-browser testing, accessibility audits, API contract tests. |

---

## 7. Monitoring and operations

| | |
|---|---|
| **Health check** | None automated. By hand: open `…/exec?type=gallery`. Healthy = JSON with a `photos` array and no `error` field. Then load the home page and check the slideshow, event cards and footer appear. |
| **Logs** | Apps Script → Executions: run history and errors. Google keeps these for a limited period. GitHub → repo → Actions / Pages: deploy history. Visitors' browser consoles show fetch errors. No central logging. |
| **Alerts** | None. Problems are found when someone notices the site. |
| **Scheduled jobs** | None. Planned: time and on-edit Apps Script triggers to keep the cache warm (§8). |
| **Usage limits and quotas** | Apps Script consumer quotas, e.g. daily URL-fetch and execution-time limits; the 5-minute cache keeps sheet reads low. CacheService: 6-hour maximum, 100 KB per value. GitHub Pages: 1 GB site size, soft 100 GB/month bandwidth. Elfsight: plan limits on widget views. Google Drive thumbnails: not documented as a CDN and may be rate-limited under heavy traffic. |
| **Common failures and fixes** | Sheet edit not showing → 5-minute cache → Website → Refresh website now in the sheet. Image missing → Drive file not shared "Anyone with the link", or inserted into a cell instead of linked → share the file or use a link. "We couldn't load…" → API error or wrong URL → Apps Script → Executions shows the real error (visitors only see `Could not load data`); check tab and header names, and that `API_URL` matches the deployment. New column ignored → Apps Script not redeployed → redeploy a new version. Header/footer missing locally → file opened directly → use `npx serve`. Full table in HANDOVER.md §10. |

---

## 8. Known limitations and technical debt

| Item | Impact | Planned action / owner | Target date |
|---|---|---|---|
| ~7 s API response when the 5-minute cache has expired (mostly Google starting the script and opening the spreadsheet) | First visitor after a quiet spell waits for events or gallery | "Always-ready cache": 6-hour cache plus timer and on-edit triggers (HANDOVER.md §12). Agreed, not built. | Not set |
| `code.gs` in the repo is a hand-copied mirror of the deployed script | Repo and live API can drift apart | Redeploy after every `code.gs` change; could use `clasp` later | Ongoing |
| No automated tests, monitoring or alerts | Breakages are found by people | Accept for now (low criticality) | N/A |
| Elfsight widget loaded unpinned | Third-party code risk; extra page weight | Review whether the Instagram feed is still wanted | Next review |
| Photos of people (including children) in the public repo's history | Removing one fully needs a history rewrite | Confirm consent before launch (HANDOVER.md §12) | Before launch |
| Google Drive used as image host | Not a CDN; large files slow pages; sharing must be set per file | Keep files reasonably small; re-upload large PNGs as JPG | Ongoing |
| "About us" drop-down doesn't open by touch on tablets wider than 800 px | Committee reachable only via About page or footer on those devices | None planned | N/A |
| Owner and backup maintainer not recorded | Knowledge concentrated in one person | Name them in §1 | Before launch |

---

## 9. Update and patching policy

| | |
|---|---|
| **What is pinned** | Nothing third-party: there are no packages. The Apps Script deployment is pinned to a numbered version until it's redeployed. |
| **What updates automatically** | Google Apps Script runtime, GitHub Pages, Cloudflare, Google Fonts and the Elfsight script, all updated by their vendors without our involvement. |
| **How security advisories are monitored** | No formal monitoring. Re-check §3.3 and §3.5 at each 6-monthly review, and act on vendor notices sent to the account owners (Google, GitHub, Cloudflare, Elfsight). |
| **Target time to patch critical vulnerabilities** | Within 7 days for anything in our own code. If a third-party script is compromised, remove it from the page the same day (for Elfsight, delete the two lines in `index.html`). |
| **Last dependency / base image update** | N/A: no dependencies or images. Last Apps Script redeploy: 16 Nov 2026 (`code.gs` as of commit `39ef985`). |

---

## 10. Key decisions (ADR log)

The full list is in HANDOVER.md §11. Architecture-level decisions:

| Date | Decision | Reason | Alternatives rejected |
|---|---|---|---|
| 28 Sep 2026 | Plain static site on GitHub Pages, no build step or framework | Free, simple for volunteer maintainers, nothing to patch | Static-site generators, hosted CMS |
| 28 Sep 2026 | Shared header and footer as partials loaded by `script.js` | Edit once instead of on every page | Copy-pasted markup; a build step |
| 28 Sep 2026 | Content from one Google Sheet via an Apps Script JSON API (events first; gallery and committee added 7 Oct 2026) | Committee already uses Google Sheets; no server to run; free | Hosted CMS; editing HTML directly |
| 7 Oct 2026 | Hidden committee members filtered in `code.gs`, not in the browser | Hidden details never leave the sheet | Filtering client-side |
| 16 Nov 2026 | `code.gs` auto-creates only the tabs and columns the site reads | Leftover columns from removed features piled up | Never auto-create; create everything |
| 16 Nov 2026 | Read link details per column in `code.gs`; smaller Drive image sizes; browser-cached gallery list; home page prefetches the first gallery photos | Gallery felt slow (Review 3) | Self-hosting images; a saved copy of the data in the repo (not yet) |
| 16 Nov 2026 | Banner photos for About and Get involved chosen from the Gallery tab (Page Photo), with built-in fallback | Committee can change photos without code | Hard-coded photos only |
| 19 Nov 2026 | Both page banners use one 21:9 shape | One photo size fits both pages | Different shapes per page |

---

## 11. Change history of this document

| Date | Author | Change |
|---|---|---|
| 19 Nov 2026 | Kenneth (with Claude Code) | Initial version, from the template and HANDOVER.md |

---

## Completion checklist

Before marking this document **Current**, confirm:

- [x] A new maintainer could run, deploy and roll back the service using only this document and the linked repo (with HANDOVER.md)
- [x] Every runtime, base image and system package is listed with its version (§3.1–3.2): none beyond vendor-managed platforms
- [x] The architecture diagram shows every external system and every public route
- [x] An SBOM exists and is generated automatically, or the manual process is documented (§3.4)
- [x] All secrets are listed by name with their location, and none appear in this document (§5): there are none
- [x] Personal data is identified, with a retention and deletion approach (§4)
- [x] End-of-life dates for the runtime and platform are recorded (§3.1)
- [ ] A named owner and backup maintainer are recorded (§1)
