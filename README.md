# BEC – Google review signature

Hosts the images for the Google review card used in the email signature of BEC.
The card has two separate links: the review area opens BEC's Google review page,
and the word "hier" in the grey feedback line below it opens an email to bec-gbr@gmx.de.

| File | Purpose |
| --- | --- |
| `bec-review-widget.html` | The signature card. Open it in Chrome, press Ctrl+A, Ctrl+C and paste it into Gmail's signature editor. |
| `bec-logo.png` | BEC logo, redrawn from a small original, transparent background (shown at 160×88 px, stored at 2×). |
| `google-g.png` | Google "G" badge (shown at 30×30 px, stored at 3×). |
| `karte-kopieren.html` | Copy page for writing in GMX (or any webmail that strips design): one button copies the card, then Ctrl+V into the email. Bookmark it next to GMX. |
| `bec-card-image.png` | The card as one image, linked to the review page (shown at 340×356 px, stored at 3×). Used by the copy page. |
| `bec-feedback-image.png` | The grey feedback line as an image, linked to the email address (shown at 340×33 px, stored at 3×). |

The images are served with GitHub Pages:

- https://sumrizeventure.github.io/bec-signature/bec-logo.png
- https://sumrizeventure.github.io/bec-signature/google-g.png
- https://sumrizeventure.github.io/bec-signature/bec-card-image.png
- https://sumrizeventure.github.io/bec-signature/bec-feedback-image.png

Copy page for GMX: https://sumrizeventure.github.io/bec-signature/karte-kopieren.html

**Keep this repository public and keep the file names.** Emails that have already
been sent load the images from these addresses. To swap an image, upload a
replacement with the same name and size.

## GoHighLevel (automatic emails)

GHL's workflow email editor rewrites normal card code (links turn blue and underlined, the
button disappears). `ghl-code.txt` is the card as images with links, which GHL keeps:
open the workflow's Send Email action, switch the editor to source code, and paste the
content of `ghl-code.txt` where the card should appear.

| File | Purpose |
| --- | --- |
| `ghl-code.txt` | Paste-ready code for GHL: card image (links to the review page) + feedback line image (opens the email). |
| `bec-card-image.png`, `bec-feedback-image.png` | Same images as the GMX copy page uses. |

## Premium variant

`bec-premium-review-widget.html` is the same card in the premium style: the logo sits on a
black "card face" image (`bec-card-face.png`, graphite with a soft shadow, no chip, so it
does not look like a payment card), the card has 18px corners and no divider. Install it like
the normal card. `ghl-code-premium.txt` is its image version for GoHighLevel
(`bec-premium-card-image.png`, `bec-premium-feedback-image.png`).

## Premium: Twin design (Dec 2026)

`bec-premium-review-widget.html`: Twin design (face `bec-card-face-v2.png`, button image `bec-cta-v1.png`).
The CTA button is an image, a twin of the card face (same width and corners), so dark mode in
the Gmail app cannot make it unreadable. Earlier premium images stay online for emails already
sent. `ghl-code-premium.txt` still shows the earlier premium design.

### White version

`bec-premium-white-review-widget.html`: white Twin card (face `bec-card-face-white-v1.png`, green logo; button `bec-cta-white-v1.png`).
