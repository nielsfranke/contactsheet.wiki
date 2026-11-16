# ContactSheet

**Self-hosted photo delivery for photographers.** Upload your shoot, organize it into galleries, and share a clean link with your client — with optional passwords, watermarks, downloads, and client feedback.

This wiki is the user guide for photographers running the app. For architecture and contributor notes, see the `docs/` folder in the repository.

## Guides

- **[[Galleries and Organizing]]** — create galleries, nest them, upload photos & video, reorder and move things around, and see where clients have been active.
- **[[Lightroom Plugin]]** — export or publish straight from Lightroom Classic, and read client picks back into your catalog.
- **[[Capture One Plugin]]** — publish straight from Capture One (macOS) into a gallery, with editable export recipes.
- **[[Sharing and Access]]** — share links, custom URLs, passwords, expiry, and reverse-proxy domains.
- **[[Client Review and Feedback]]** — Showcase vs Review modes, flags/likes/comments, annotations, collections, client uploads (with optional approval), live updates, downloads, insights & analytics.
- **[[Branding and Settings]]** — logo & masthead, accent color, footer, gallery defaults, watermarks, and where each setting lives.
- **[[Self-Hosting and Deployment]]** — Docker Compose, environment variables, updating, and backups.
- **[[Development]]** — run the backend & frontend locally to hack on the code.
- **[[Translating]]** — help translate the app into your language via Weblate (no code required).
- **[[Screenshots]]** — a visual tour of the admin and client experience.

## First steps

1. **First-run setup.** On a fresh install, visiting `/admin` redirects you to `/setup`, where you choose your admin username and password. After that, normal login applies.
2. **Make it yours.** Go to **Settings → Branding** to set your studio name, upload a logo, and pick an accent color. See **[[Branding and Settings]]**.
3. **Create your first gallery.** From **All galleries**, click **New gallery**, give it a title, and pick a mode (Showcase or Review). See **[[Galleries and Organizing]]**.
4. **Upload photos**, then **share the link**. See **[[Sharing and Access]]**.

## Concepts at a glance

- **Gallery** — a collection of photos (and/or sub-galleries) you share with a client.
- **Mode** — how the client sees a gallery: **Showcase** (a polished, view-only gallery) or **Review** (a feedback space with flags, likes, comments). You set a default and can switch per gallery.
- **Share link** — the public URL (`/g/your-slug`) you send to clients; protect it with a password if you like.
- **Admin vs client** — you work in `/admin`; clients only ever see the public gallery at the share link.
