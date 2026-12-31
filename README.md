# ورقك — Waraqak

دليل عربي للأوراق الحكومية المصرية: المستندات المطلوبة، الرسوم، الخطوات، ورابط المصدر الرسمي وتاريخ فحصه لكل معلومة.

Arabic guide to Egyptian government paperwork. For each procedure it lists the documents, the fee, the steps, whether it can be done online, and the official source for every fact with the date it was checked.

## What is in here

- `index.html` — the whole site: markup, styles, data and the search script in one file, no build step, no tracking.
- `data.json` — the same records in plain JSON, if you want to reuse them. It mirrors the records in `index.html`; when one changes, change both.
- `fonts/` — IBM Plex Sans Arabic (SIL Open Font License), self-hosted woff2, Arabic and Latin subsets for 400/600/700.
- `assets/` — the two photographs, two widths each, from Pexels under their free licence (credited in the page footer).

## The rules the content follows

- Every fact names the government page it came from and the date it was checked.
- Where the authority does not publish a fee, the page says so and links the page. No number is guessed, and no figure from an undated page is reused.
- The page never promises that a list is complete or that following it guarantees the paper.
- The last word belongs to the official page, and the page says that.

Facts checked 22 December 2026. Ten procedures: national ID, birth certificate, death certificate, passport, criminal record, driving licence, tax card, commercial register, power of attorney, family record.

## Reading size and touch targets

Body text is 19px on every screen (16px for secondary lines), headings scale from 26px, and every link, button and row that a finger has to hit is at least 44px tall. That is the floor the page is measured against: nothing under 14px, nothing tappable under 44px, at 320px wide and up.

## Run it

Open `index.html`. That is it. No server, no build, no account.
