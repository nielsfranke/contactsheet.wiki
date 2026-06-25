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
- **Accent color** — buttons and highlights across the admin UI, plus accent details in client galleries (footer icons, mode chips, etc.).
- **App icon & favicon** — derived automatically from your branding: your **logo** if uploaded, else a **monogram** of your studio name on your accent color, else a default mark. ContactSheet is also **installable** as an app ("Add to Home Screen" / desktop) — the install icon and its theme color follow your branding too. (Browsers cache favicons hard; a change may need a refresh or a fresh tab to show.)

### Footer

The **Footer** page configures the branding footer shown at the bottom of **every client gallery**: business name, website link, and accent-colored contact/social icons (email, phone, Instagram, Facebook, X, TikTok, YouTube, LinkedIn). Toggle it on and fill in only the fields you want.

![The branding footer at the bottom of a client gallery: website and accent-coloured contact icons](screenshots/11-branding-footer.jpg)

## Client galleries

### Gallery Defaults

- **Mode presets** — the default look & behaviour for newly created **top-level** galleries, one preset per mode (Showcase / Review). Existing galleries aren't affected; sub-galleries inherit their parent instead.
- **Rating style** — how clients rate photos across the whole instance: **color flags** or **1–5 stars**. One or the other, never both. Switching is **non-destructive** — flags and stars are stored separately and neither is converted or cleared, so you can flip back and forth without losing review work. See **[[Client Review and Feedback]]**.
- **High-resolution previews** — sharper thumbnails and lightbox images for retina screens (uses more disk/bandwidth; toggling re-renders existing previews in the background).
- **Lightbox backdrop** — the tone behind the full-screen viewer: **Dimmed**, **Black**, **White**, or **Frosted** (a translucent white). White and Frosted use dark controls. Applies to client galleries and your admin gallery view.

## Workspace (just for you)

Personal admin preferences that **never** affect clients:

- **Theme** — light or dark admin UI.
- **Gallery photo grid** — match the client view, or use your own density (layout, size, spacing, corners) while you work inside a gallery.
- **Gallery overview** — the cover grid on **All Galleries**: thumbnail size, cover shape (square/aspect), spacing, corners, and sort order.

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

## Per-gallery settings

Beyond the instance-wide settings above, each gallery has its own **Settings** dialog (open it from the gallery's sidebar). Changes **save automatically** as you make them (a subtle "Saving…/Saved" indicator shows progress) — there's no Save button; just close the dialog when you're done. *Applying settings to sub-galleries* and *setting a password* stay explicit buttons. Tabs:

- **General** — title, subtitle, downloads, client uploads (+ optional approval queue), and per-gallery notifications.
- **Look** — grid & lightbox appearance: layout, preview size/spacing/corners, background brightness, and show filename / EXIF / IPTC. In **Showcase** mode it also has the **opener** (header image, heading font & size, and **title position** — a 3×3 picker that anchors the gallery title anywhere over the full-screen hero, from top-left to bottom-right; centered by default).
- **Review** *(Review mode only)* — client feedback: color flags (or star ratings, per the instance **Rating style**), likes, team voting, comments, annotations, collections. See **[[Client Review and Feedback]]**.
- **Security** — password, expiry, standalone access, and **watermark**.

![The per-gallery Settings dialog: pick the client mode and fine-tune each tab](screenshots/10-edit-gallery-dialog.jpg)

### Watermarks

Per gallery, under **Settings → Security**:

- **Image** watermark (upload a PNG/WebP) or **text** watermark (your studio name, with auto-contrast).
- Control **opacity**, **size** (S/M/L), and **position** (a 9-point grid).
- Watermarks are composited onto the on-screen previews only — **original downloads and videos are never watermarked**.

---

Back to the **[[Home]]** index.
