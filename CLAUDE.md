# tum-study-DE: German/English recruitment landing page

Context for anyone, human or Claude, working in this repository.

## What this is

A one-page GitHub Pages site, the German/English twin of the Portuguese/English page in
[PhelpsWeisz/tum-study](https://github.com/PhelpsWeisz/tum-study). It is meant for notices in
Munich, such as a museum notice board. Live address once Pages is on:
https://phelpsweisz.github.io/tum-study-DE/

It recruits participants for an online study: a TUM master's thesis on paintings and decisions.
The study itself runs on Pavlovia, not here.

Printed notices carry a QR code to this page with a tag, for example
`https://phelpsweisz.github.io/tum-study-DE/?src=mu_example`. The tag tells the study which
notice a participant came from.

The study only works on a computer, so the page behaves differently by device:

- **On a computer** it forwards straight to the study, passing the tag along.
- **On a phone or tablet** it explains that a computer is needed and helps people send themselves
  the link: Share (native share sheet, only where supported), e-mail, WhatsApp, Copy link, and a
  small-print "continue on this device anyway" link.

## Study facts (use these exact facts in any new material)

- About 40 minutes, on a computer, in English, anonymous, unpaid.
- Study link: `https://run.pavlovia.org/PhelpsO/Felipe_Experiment_Release`, with `?src=<tag>` appended when there is a valid tag. The same study as the Portuguese page; only the tags differ.
- Title: "Gemälde und Entscheidungen" / "Paintings and decisions". Subtitle: "Teilnehmende gesucht" / "Participants wanted".

## Files

| File | What it is |
|---|---|
| `index.html` | The landing page. **Once its URL is printed on notices, never rename or move it.** |
| `editor.html` | A form-based editor for the texts and block layout of `index.html`, with live preview and publish-to-GitHub. Live at `/tum-study-DE/editor.html`. |
| `fonts/Lora-latin.woff2` | Self-hosted Lora (Latin subset, variable weight 400–700; covers ä, ö, ü, ß and „ “). |
| `fonts/OFL.txt` | Lora's SIL Open Font License. Keep it next to the font. |

Everything in this repository is published on GitHub Pages and is public. Never commit anything private.

## Rules for `index.html`

### Behaviour: do not change

The `<script>` block at the bottom must stay as it is unless the owner explicitly asks for a
behaviour change. It is the same code as the Portuguese page; only five message strings are
translated (e-mail subject, message body, share title, and the two copy messages). It does the following:

- Reads the tag from `?src=` and accepts it only if it matches `/^[a-z0-9_]{1,32}$/`. Anything else means no tag.
- `isHandheld()` detects phones and tablets, including iPads that present themselves as Macs (Mac user agent plus touch).
- Computers are forwarded immediately with `window.location.replace(link)`.
- On handhelds it fills in the e-mail (`mailto:` with subject and body), WhatsApp (`wa.me` with text), Share and Copy actions. Copy has a select-the-text fallback.

If a behaviour fix is ever needed, make it in both repositories so the two pages stay in step.

### Privacy: do not weaken

- No analytics, cookies, localStorage, forms, or requests to any other host. That means no Google Fonts, no CDNs, no external images.
- Keep the `Content-Security-Policy`, `referrer` (`no-referrer`) and `robots` (`noindex, nofollow`) meta tags. The CSP allows only inline style and script, `data:` images and `font-src 'self'`.
- A new font must be self-hosted in `fonts/` with an open licence.

### Markers the editor depends on

`editor.html` finds content through attributes in `index.html`. Keep them when editing by hand:

- `data-edit="key"` marks an element whose content is plain text only (no tags inside). German keys end in `_de`, English ones in `_en`.
- `data-block="key"` marks each direct child of `<section id="phone">`. The editor reorders and hides these. Everything between blocks must be whitespace only.
- The class `is-hidden` hides an element. Buttons and boxes the script uses (`#b-share`, `#b-mail`, `#b-wa`, `#b-copy`, `#linktext`, `#status`, `#b-anyway`, `#desk-link`) must never be deleted, only hidden, or the script breaks.
- The five message strings inside the script are edited by matching their exact surrounding code. If you rewrite those lines, update the `JS` patterns in `editor.html`.

## Look and language

- **Colours:** deep burgundy `#6E1F1A` and antique gold `#B08A3E` on warm off-white `#F6F0E4`. The full set of tokens, including the dark-mode variant, is in the `:root` block of `index.html`.
- **Type:** Lora (serif) for titles. The system sans-serif font for body text.
- **Motif:** a gilded double-rule frame with small gold diamonds at the corners, and a "P◆D" monogram (Paintings and Decisions) in a double gold ring, shared with the Portuguese page.
- **Not allowed:** painting images, the TUM logo or any other institutional logo.
- **Accessibility:** WCAG AA contrast in light and dark mode, tap targets of at least 48 px, no horizontal scroll at 320 px.
- **Languages:** German first, English second and visually quieter.
- **German:** standard German with the formal "Sie". "Teilnehmende" is used as the gender-neutral form. German quotation marks are „…“.

## Notice tags

Tags are lower-case letters, digits and underscores, 1–32 characters. Give each notice location
its own tag so participants can be traced to a venue, and keep them distinct from the Porto tags
(for example a `mu_` prefix for Munich). A tag with capitals or a hyphen is silently dropped by the
page, so check every tag against the pattern before printing a QR code.

## How to verify a change

Test with Playwright before publishing. The checks used so far:

1. **Desktop**, 1280×800 with a tag: forwards to the Pavlovia URL with the tag. Intercept `run.pavlovia.org` so no real study session starts. To photograph the brief "Studie wird geöffnet…" screen, hold the intercepted request and take a raw CDP screenshot, since Playwright's own screenshot waits for the pending navigation.
2. **Handhelds**: iPhone 13, Pixel 7, iPad Pro 11, and an iPad with a Mac user agent plus touch. The phone page shows, every href carries the tag, and Copy puts the exact link on the clipboard.
3. **Bad tags**: `PM_MNSR`, `pm-mnsr`, `%3Cscript%3E`, empty, and 40 characters all give the link without a tag.
4. **Network**: no request to any host other than the page's own.
5. **Layout**: light and dark mode at 320 px and 390 px, no horizontal scroll.
6. **Editor**: loading and downloading an untouched page gives a byte-identical file.

## Publishing

- Commit to `main`. GitHub Pages redeploys in one to two minutes. Then check the live URL.
- GitHub rejects pushes whose commit e-mail is private. Commit as the GitHub noreply identity:
  `PhelpsWeisz <149685284+PhelpsWeisz@users.noreply.github.com>`.
- Every change can be undone with `git revert <commit> && git push origin main`.
