# Branding and Settings

Settings live at **/admin/settings**, grouped by topic. This page covers what each group does.

![Instance settings — branding, gallery defaults and workspace](screenshots/07-admin-settings.jpg)

## Branding

Your studio identity, in one place.

- **Studio name** — shown in the admin sidebar and the client gallery header.
- **Logo** — upload PNG/JPEG/WebP/SVG. Shown in the sidebar masthead and the gallery header.
- **Sidebar display** — choose **Logo + name**, **Logo only**, or **Name only**. (With no logo uploaded, the name always shows so the box is never empty.)
- **Tagline** — an optional small line under the name (e.g. "Portrait Photography").
- **Name font & color** — pick a display font and color for the studio name, for a wordmark feel without a logo image.
- **Accent color** — buttons and highlights across the admin UI, plus accent details in client galleries (footer icons, mode chips, etc.). If the color has too little contrast for the light or dark admin theme (say, black on dark), buttons and focus rings in that theme use the theme's own color instead, and the Branding page tells you so.
- **App icon & favicon** — derived automatically from your branding: your **logo** if uploaded, else a **monogram** of your studio name on your accent color, else a default mark. ContactSheet is also **installable** as an app ("Add to Home Screen" / desktop) — the install icon and its theme color follow your branding too. (Browsers cache favicons hard; a change may need a refresh or a fresh tab to show.)

### Footer

The **Footer** page configures the branding footer shown at the bottom of **every client gallery**: business name, website link, and accent-colored contact/social icons (email, phone, Instagram, Facebook, X, TikTok, YouTube, LinkedIn). Toggle it on and fill in only the fields you want.

![The branding footer at the bottom of a client gallery: website and accent-coloured contact icons](screenshots/11-branding-footer.jpg)

Below it sits a small **legal strip** — *Imprint · Privacy · Source · Support* — which is a separate thing: it appears on every public page (galleries, plus the login and first-run setup screens) and is **not** governed by the branding-footer toggle. What it contains is configured under **General → Legal pages**, below.

## Client galleries

### Gallery defaults

- **Mode presets** — the default look & behaviour for newly created **top-level** galleries, one preset per mode (Showcase / Review). Existing galleries aren't affected; sub-galleries start from their parent instead — or from the parent folder's own **sub-gallery template**, see **[[Galleries and Organizing]]**.
- **Rating style** — how clients rate photos across the whole instance: **Color flags**, **Stars 1–5**, or **Both** side by side (Lightroom-style — flags for select/reject, stars for grading). Switching is **non-destructive** — flags and stars are stored separately and neither is converted or cleared, so you can flip between the three without losing review work. See **[[Client Review and Feedback]]**.

#### Viewing

Applies to every gallery, for clients and your admin grid alike.

- **High-resolution previews** — sharper thumbnails and lightbox images for retina screens (uses more disk/bandwidth; toggling re-renders existing previews in the background).
- **Auto-fill gallery header** *(off by default)* — when a gallery has no header image set by hand, use one of its own photos for the opener automatically, so galleries look finished without extra work. The pick is **stable** per gallery (it won't change between visits or churn link previews), deliberately differs from the cover so the banner and the card aren't the same shot, and respects watermarks. A header you set by hand always wins.
- **Lightbox backdrop** — the tone behind the full-screen viewer: **Dimmed**, **Black**, **White**, or **Frosted** (a translucent white). White and Frosted use dark controls. Applies to client galleries and your admin gallery view.
- **Zoom control** and **Maximum zoom** — the desktop zoom slider in the photo viewer (Review galleries and your admin gallery view; never Showcase). Switch it off entirely, or cap it at **200 % / 300 % / 400 %** of the fitted photo, or at the photo's **Original size** (its real 1:1 pixels). Pinch-zoom on phones and tablets is unaffected. See **[[Client Review and Feedback]]**.

## Workspace (just for you)

Personal admin preferences that **never** affect clients:

- **Theme** — light or dark admin UI.
- **Language** — the language of your admin area (clients see galleries in their own browser language).
- **Gallery photo grid** — match the client view, or use your own density (layout, size, spacing, corners) while you work inside a gallery.
- **Gallery overview** — how galleries are shown on **All galleries** (and in a gallery page's sub-galleries block): thumbnail size, cover shape (square/aspect), spacing, corners, sort order, and:
  - **On larger screens** — **Grid** (sized by the thumbnail size), a dense **Compact** grid, or **List** rows. Also switchable from the overview toolbar.
  - **On phones** — the cover grid or compact rows. Also switchable from the overview toolbar on a phone.
  - **Folder mosaic** *(on by default)* — a folder without a cover of its own shows the covers of its sub-galleries instead of its name.

## Notifications

Get a message when something happens in a gallery — a client leaves a **comment**, saves a **selection**, **flags/likes/votes** a photo, or **opens the share link**. Found under **Settings → Notifications**.

- **Master switch** — turn notifications on or off for the whole instance. You can silence an individual gallery from its own **Settings → General** ("Notify me about this gallery").
- **Events** — choose which kinds of activity to hear about. "Share link opened" is chatty, so it's off by default.
- **Channels** — where notifications are sent. Pick a service and fill in the fields — no need to know any URL syntax:
  - **Email** (your SMTP server), **Pushover**, **ntfy**, **Discord**, **Telegram**, **Slack**.
  - **Custom** — paste a raw [Apprise](https://github.com/caronc/apprise/wiki) URL for any of the 100+ other services Apprise supports.
  - Add as many channels as you like; each has an **Enabled** switch and a **Test** button that sends a one-off message so you can confirm it works.
  - Secret fields (tokens, passwords) are hidden after saving — leave them blank to keep the stored value, or type a new one to replace it.
- **Message** — customise what each notification says: an editable template per event type plus the title, with placeholders like `{author}`, `{count}` and `{gallery}` filled in automatically. Leave a field blank to keep the default wording. A separate **Include gallery link** switch (on by default) appends the public gallery URL to each message — added only when a **Public base URL** is set.
- **Bundling window** — how often queued events are sent (15–3600 s). Bursts within the window are combined into a single message per gallery, so a client flagging 30 photos doesn't flood your inbox.

## General

- **Public base URL** — the origin used to build client share links when galleries are reached through a reverse proxy on a different domain. See **[[Sharing and Access]]**.
- **Activity log → Log visitor IP addresses** *(off by default — IPs are personal data)* — stores the client IP on opens, downloads and uploads. It's also what records gallery **views**, so the Views figures in Insights & analytics need it. **Keep IPs for (days)** erases stored IPs from older entries; the entries themselves stay.
- **Backup & restore** — full-instance backup archives and restore. See **[[Self-Hosting and Deployment]]**.

### Legal pages

Two free-text fields — **Imprint** and **Privacy policy** — publish `/impressum` and `/privacy` and link them from the legal strip at the bottom of every client gallery. Useful if you're in a jurisdiction that requires an imprint (Germany's *Impressumspflicht*, for one).

- **Leave a field empty** and its link disappears and the page 404s. Nothing is published until you write it.
- The text is rendered as **plain text with your line breaks preserved** — never as HTML, so nothing you paste can execute in a client's browser.

### Source and support links

- **Source** — every public gallery carries a **Source** link. ContactSheet is AGPL-licensed, which obliges you to offer the running source to the people who use it over the network — your clients — so this link **can't be switched off**. If you run a modified build, point **Source code URL** at your own repository so it offers the version actually running.
- **Support** — an optional link to the ContactSheet project's donation page in the same strip. It's **on for new installations and stays off for existing ones**, so upgrading never adds a donation link to galleries you've already delivered. Toggle it here.

## Per-gallery settings

Beyond the instance-wide settings above, each gallery has its own **Settings** dialog (open it from the gallery's sidebar, or from a chip in the gallery's page heading). Changes **save automatically** as you make them (a subtle "Saving…/Saved" indicator shows progress) — there's no Save button; just close the dialog when you're done. *Applying settings to sub-galleries* and *setting or removing a password* stay explicit buttons. Tabs:

- **General** — title, subtitle, downloads, client uploads (+ optional approval queue and **Allow large files**), per-gallery notifications, and **Sub-gallery defaults** (a Showcase and a Review template for new children — see **[[Galleries and Organizing]]**).
- **Look** — grid & lightbox appearance: layout, preview size/spacing/corners, background brightness, and show filename / EXIF / IPTC. In **Showcase** mode it also has the **opener** (header image, heading font & size, and **title position** — a 3×3 picker that anchors the gallery title anywhere over the full-screen hero, from top-left to bottom-right; centered by default).
- **Review** *(Review mode, or Showcase with "Let clients switch to Review" on)* — client feedback: color flags (or star ratings, per the instance **Rating style**), likes, team voting, comments, annotations, collections. See **[[Client Review and Feedback]]**.
- **Security** — password (**Set** / **Remove**), expiry, standalone access, and **watermark**.

![The per-gallery Settings dialog: pick the client mode and fine-tune each tab](screenshots/10-edit-gallery-dialog.jpg)

### Watermarks

Per gallery, under **Settings → Security**:

- **Image** watermark (upload a PNG/WebP) or **text** watermark (your studio name, with auto-contrast).
- Control **opacity**, **size** (S/M/L), and **position** (a 9-point grid).
- Watermarks are composited onto the on-screen previews (and a link preview that falls back to a photo) — **originals and videos are never watermarked**.
- Because originals stay clean, an active watermark **turns off original downloads** for that gallery: clients don't see download buttons, and single-photo and ZIP downloads are refused even with Downloads on. A watermarked sub-gallery is also left out of its parent's ZIP.

---

Back to the **[[Home]]** index.
