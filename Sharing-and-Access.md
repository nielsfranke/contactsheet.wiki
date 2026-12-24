# Sharing and Access

Every gallery has a public **share link**. Clients only ever see that link — never your admin area.

## The share link

Open a gallery and click **Share** (in the page heading or the sidebar). The dialog shows the full link (`https://your-domain/g/your-slug`) with a **Copy** button.

### Custom URLs (slugs)

The slug after `/g/` is editable. In the Share dialog you can:

- **Use gallery name** — slugifies the title (e.g. `acme-corporate`, with `-2`/`-3` on collision).
- **Random short** — an 8-character code.
- **Custom** — type your own (lowercase letters, numbers, hyphens). You'll get a warning if it's already taken.

A short, guessable slug is convenient but easier to find. If a gallery has **no password** and a name-based or hand-picked slug, the Share dialog warns you — add a password for anything sensitive.

### Link previews

When you paste a share link into iMessage, WhatsApp, Slack, Discord, and the like, it **unfurls** into a rich preview with the gallery's **name** and **cover image** (Open Graph / Twitter card) instead of a bare URL. Password-protected galleries reveal the name but **never** the cover. If the preview falls back to one of the gallery's photos, a watermark is applied to it just like in the gallery. The preview is generated without touching your activity log — a link-scraper unfurl never counts as a client opening the gallery.

## Passwords

Set a **password** in the gallery's **Settings → Security** and click **Set**. Clients then hit a password gate before they can view the gallery. This is the privacy mechanism for guessable links.

- **Changing** the password locks out everyone who entered the old one — they have to enter the new one.
- **Remove** (next to the password field) takes the password off again, after a confirmation; anyone with the link can then open the gallery.
- A password-protected gallery shows a **Password** chip in its page heading.
- Its photos, and its uploaded header and cover images, are only served to visitors who have entered the password — a copied image link doesn't get around the gate.

## Expiration

Give a gallery an **expiry date** in its **Settings → Security** to automatically cut off access after a deadline (e.g. a proofing window). The chosen day is included: the gallery stays open until midnight in your time zone. After that the gallery, its photos and its header and cover images stop loading. The date shows as a chip in the gallery's page heading.

## Standalone access (hide parent navigation)

When you share **one sub-gallery** from a larger project, enable **hide parent navigation** so the client can't browse up to the parent or sibling galleries. They see only what you sent them.

## Reverse-proxy / custom domain

If clients reach galleries through a different domain than your admin host (common behind a reverse proxy, e.g. `gallery.example.com`), set the **Public base URL** in **Settings → General**. Share links are then built from that origin. Leave it blank to use the current host.

## What the client sees

The client experience depends on the gallery's **mode**:

- **Showcase** — a polished, full-bleed gallery with your typography and branding.
- **Review** — a feedback space where clients flag, like, comment, and build collections.

![Showcase client view: a full-bleed cover opener with the gallery title](screenshots/05-public-gallery.jpg)

Container galleries (sub-galleries but no own photos) show their children as cover cards with a breadcrumb. See **[[Client Review and Feedback]]** for the full breakdown, and **[[Branding and Settings]]** for look & feel.

![A container gallery: sub-galleries shown as cover cards with a breadcrumb](screenshots/08-public-nested.jpg)

---

Next: **[[Client Review and Feedback]]** — let clients pick favourites and give feedback.
