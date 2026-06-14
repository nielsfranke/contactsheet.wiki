# Branding and Settings

Settings live at **/admin/settings**, grouped by topic. This page covers what each group does.

## Branding

Your studio identity, in one place.

- **Studio name** — shown in the admin sidebar and the client gallery header.
- **Logo** — upload PNG/JPEG/WebP/SVG. Shown in the sidebar masthead and the gallery header.
- **Sidebar display** — choose **Logo + name**, **Logo only**, or **Name only**. (With no logo uploaded, the name always shows so the box is never empty.)
- **Tagline** — an optional small line under the name (e.g. "Wedding Photography").
- **Name font & color** — pick a display font and color for the studio name, for a wordmark feel without a logo image.
- **Accent color** — buttons and highlights across the admin UI, plus accent details in client galleries (footer icons, mode chips, etc.).

### Footer

The **Footer** page configures the branding footer shown at the bottom of **every client gallery**: business name, website link, and accent-colored contact/social icons (email, phone, Instagram, Facebook, X, TikTok, YouTube, LinkedIn). Toggle it on and fill in only the fields you want.

## Client galleries

### Gallery Defaults

- **Mode presets** — the default look & behaviour for newly created **top-level** galleries, one preset per mode (Showcase / Review). Existing galleries aren't affected; sub-galleries inherit their parent instead.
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
- **Bundling window** — how often queued events are sent (15–3600 s). Bursts within the window are combined into a single message per gallery, so a client flagging 30 photos doesn't flood your inbox.

## General

- **Public base URL** — the origin used to build client share links when galleries are reached through a reverse proxy on a different domain. See **[[Sharing and Access]]**.

## Per-gallery settings

Beyond the instance-wide settings above, each gallery has its own **Settings** dialog (open it from the gallery's sidebar). Tabs:

- **General** — title, downloads, expiry.
- **Showcase** — opener font & size, preview size/spacing/corners, background brightness, header image. Applies when the gallery opens in Showcase mode.
- **Review** — flags, likes, comments, collections, client upload, show filename/EXIF. See **[[Client Review and Feedback]]**.
- **Security** — password, **watermark**, standalone access.

### Watermarks

Per gallery, under **Settings → Security**:

- **Image** watermark (upload a PNG/WebP) or **text** watermark (your studio name, with auto-contrast).
- Control **opacity**, **size** (S/M/L), and **position** (a 9-point grid).
- Watermarks are composited onto the on-screen previews only — **original downloads and videos are never watermarked**.

---

Back to the **[[Home]]** index.
