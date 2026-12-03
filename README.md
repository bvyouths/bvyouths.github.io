# Buona Vista Youth Network website

The website of the Buona Vista Youth Network (BVYN), live at **https://bvyouths.com**.

It's a plain HTML, CSS and JavaScript site on GitHub Pages, with no build step or packages. Events, past events, the gallery and the committee come from a Google Sheet, which a Google Apps Script web app ([`code.gs`](code.gs)) publishes as JSON. The committee updates the site by editing the sheet. No code changes are needed.

| Document | What's in it |
|---|---|
| **README.md** (this file) | Quick start and the sheet's columns |
| [HANDOVER.md](HANDOVER.md) | Full guide: page layouts, image sizes, caching, common tasks, troubleshooting, decisions |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Architecture, services, data, security, deploy and rollback |

> This repository is public. Don't commit passwords, keys or private details.

---

## Quick start

**Run locally.** You need Node.js. From the repo root:

```bash
npx serve -l 4000
```

Then open http://localhost:4000. A web server is required because the shared header and footer are loaded by script, and links have no `.html`. Opening the files directly won't work. Local pages use the live sheet.

**Make a change:**
1. Work on the `staging` branch, after pulling the latest `main`.
2. Commit and push to `staging`.
3. Open a pull request `staging → main` and merge. GitHub Pages updates in about 1–2 minutes.

> While the site is in testing, GitHub Pages serves `staging`, and `bvyouths.com` is behind a Cloudflare Access sign-in.

**Change the API (`code.gs`).** The file in this repo is only a copy. After editing it:
1. Open the Google Sheet → Extensions → Apps Script, paste the new `code.gs`, and save.
2. Deploy → Manage deployments → ✏️ Edit → Version: **New version** → Deploy.

   Don't choose "New deployment": it creates a new URL, and you'd then have to update `API_URL` in `static/scripts/api.js`.

---

## Folders

```
*.html              Pages: index (home), about, events, collaborate (Get involved), gallery, committee, 404
partials/           Shared header, footer, gallery and committee containers
static/styles/      styles.css (colours and fonts are variables at the top)
static/scripts/     script.js (partials, menu), api.js (API URL, shared helpers),
                    events.js, gallery.js, committee.js, slideshow.js, page-photo.js
static/images/      Logo, favicon, built-in photos (shown if the sheet can't be reached)
code.gs             Copy of the Google Apps Script API
CNAME               Custom domain (bvyouths.com). Don't delete
_config.yml         Keeps code.gs and the .md docs off the website (still public on GitHub)
```

---

## Sheet columns created by `code.gs`

When an editor opens the sheet, or uses **Website → Set up tabs and columns** in the sheet's menu, `code.gs` checks the sheet for the four tabs below. It creates any missing tab, and adds any missing column to the right of the last header.

- **Only these columns are ever created**: the ones the website reads (`TABS` at the top of `code.gs`). Nothing else is added.
- **Website visitors never change the sheet.** Columns are only created by an editor opening the sheet or using the menu.
- **Nothing is deleted, moved or renamed.** Other columns you add are ignored.
- **Headers** are matched ignoring capitals and extra spaces, and can be in any order. Created headers are bold, and row 1 is frozen.
- **Formatting:** created columns are plain text, so `6.30pm` or `$5/pax` stay as typed. The two checkbox columns are the exception.
- **If you add a column by hand,** format Time and Price as plain text (Format → Number → Plain text).

### `Upcoming events`

| Column | Format | What it does |
|---|---|---|
| Date | Plain text | Event date, e.g. `18 Oct 2026`, `18/10/2026` (day first), `2026-10-18`. Past dates are hidden automatically; events are sorted soonest first. |
| Time | Plain text | Shown as typed, e.g. `6.30pm to 9.30pm` |
| Location | Plain text | Shown as typed |
| Price | Plain text | Shown as typed, e.g. `$5/pax` |
| Event Name | Plain text | Title |
| Description | Plain text | Line breaks in the cell are kept |
| Link | Plain text | Sign-up link to **take part** → "Sign up ↗" button |
| Volunteer Link | Plain text | Sign-up link to **volunteer** → "Volunteer ↗" button |
| Poster | Plain text | Image link (A4 portrait). If blank, a branded card is shown instead. |
| Type | Plain text | Not displayed. `Volunteering Opportunity` adds an orange tag to the event. |

### `Past events`

Shown newest first, which is **bottom row first**, so add new ones at the bottom.

| Column | Format | What it does |
|---|---|---|
| Hero Image | Plain text | Image link (4:3 landscape) |
| Event Name | Plain text | Title |
| Event Date | Plain text | Free text, e.g. `Quarterly`, `Mar – Jul 2026`. Never used for sorting. |
| Event Type | Plain text | Small label above the title |
| Event Description | Plain text | Line breaks in the cell are kept |

### `Gallery`

Shown newest first, which is **bottom row first**. Rows without an image are skipped.

| Column | Format | What it does |
|---|---|---|
| Image | Plain text | Image link (any shape, about 1600 px on the long side) |
| Event Name | Plain text | Optional; shown on hover or tap |
| Description | Plain text | Optional; shown on hover or tap |
| Label | Plain text | Optional free text, e.g. the date |
| Homepage Header | **Checkbox** | Ticked photos make up the home page slideshow (changes every 5 s) |
| Page Photo | Plain text | `/about` and/or `/collaborate` (comma-separated) to use the photo as that page's wide banner (21:9). The newest wins; if none is chosen, the built-in photo stays. |

### `Committee`

| Column | Format | What it does |
|---|---|---|
| Name | Plain text | Required. Members appear in row order. |
| Position | Plain text | Role, under the name |
| Image | Plain text | Square photo link. If blank, the member's initials are shown instead. |
| Appointments | Plain text | Optional, comma-separated, e.g. `Membership, BV Social`; each is shown as a bubble |
| Show | **Checkbox** | Unticked = hidden. Hidden members' details never leave the sheet. |

**Images:** paste a link, not an image inserted into a cell. Google Drive files must be shared as "Anyone with the link".

**Changes take up to 5 minutes to appear,** because the API caches each response. To see an edit straight away, use **Website → Refresh website now** (menu in the Google Sheet). The full API address and endpoints are in [HANDOVER.md §4](HANDOVER.md#4-sheet--website-the-api).

**Adding or removing a column the website uses:** update `TABS` and the matching `readTab_()` call in `code.gs` together, then redeploy. This keeps the auto-created columns limited to the ones the site actually reads.
