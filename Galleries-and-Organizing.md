# Galleries and Organizing

Everything you deliver lives in a **gallery**. Galleries can hold photos, videos, and other galleries (sub-galleries) — nested as deep as you like.

## Creating a gallery

From **All Galleries**, click **New gallery**:

- Give it a **title**.
- Pick a **mode** — **Showcase** (a polished, view-only gallery) or **Review** (a feedback space). You can change this later and even set which mode the client view *starts* in. See **[[Client Review and Feedback]]**.
- Choose **Create** or **Create & Open**.

![Create-gallery dialog: a title and a Showcase/Review mode choice](screenshots/03-new-gallery-dialog.jpg)

Everything else (look, downloads, passwords, watermarks…) is configured afterward in the gallery's **Settings** — see **[[Branding and Settings]]**.

### Sub-galleries

Inside a gallery's admin view, use the **Sub-Galleries** section to create a child gallery. A new sub-gallery **inherits its parent's settings** (mode, look, behaviour), so a multi-part delivery stays consistent. New top-level galleries instead start from your **mode presets** (Settings → Gallery Defaults).

## The gallery library

**All Galleries** is a file browser:

- The **left rail** is a folder tree — your "where am I".
- The **canvas** shows what's inside the current folder, as cover cards.
- **One-click rule:** a card with sub-galleries **browses into it**; a card with no sub-galleries (a leaf) **opens its detail page** to manage photos.
- A folder that *also* has its own photos shows a **"View photos"** card as the first cell.
- To open the detail/settings of a folder you've browsed into, use the **gear** on the current breadcrumb crumb.

The current folder is in the URL (`/admin/galleries?folder=…`), so Back, refresh, and bookmarks all work.

![All Galleries: a folder tree on the left, cover cards for the current folder](screenshots/02-admin-galleries.jpg)

## Uploading photos & video

Open a gallery and **drag files onto the upload zone**, or click **Upload**. Progress is shown while images are processed into thumbnails and previews in the background.

![A gallery's admin view: per-gallery sidebar beside the photo grid and upload zone](screenshots/04-admin-gallery.jpg)

**Photos** — JPEG, PNG, WebP, **TIFF**, **PSD**, and **camera RAW** (CR2, CR3, NEF, ARW, RAF, ORF, RW2, DNG, and more) are all accepted. Your original files are stored and downloaded untouched; the gallery, lightbox, and ZIP exports use fast JPEG previews generated on upload. A few deliberate limits keep the app lean on a modest self-hosted box:

- **RAW** is previewed from the **camera's embedded JPEG** — no slow demosaic and no heavyweight RAW engine baked into the image. Modern cameras embed a full-resolution preview; some older compacts embed only a small one, so their preview is lower-res. The original RAW always downloads in full.
- **PSD** shows its flattened composite — save with *Maximize Compatibility* in Photoshop so a preview is embedded; layers aren't read. **PSB** (Photoshop large-document) isn't supported.
- The default per-file upload limit is **300 MB** (configurable). Unrecognized files are rejected with a clear message.
- **Content search**, when enabled, indexes these formats too — for RAW it uses the same embedded preview.

**Video** is supported with **no transcoding** — files are stored and streamed as-is:

- Accepted: **MP4, MOV, WebM**, up to **2 GB**.
- Browsers play H.264/VP9 natively. **H.265/HEVC and ProRes will upload but may not play in-browser** (a limitation of not transcoding).
- Video tiles show a play badge; the grid uses the first frame as a poster.

## Organizing photos

Inside a gallery:

- **Reorder** — with **Manual** sort active, drag thumbnails to set their order.
- **Sort** — by Manual, File Name, Date Added, or **Capture Date** (EXIF `DateTimeOriginal`; photos without a capture date sort last). The sort you pick is **remembered as your default** for the next gallery, and the client gallery starts from that same default (the **All Galleries** overview sorts by date, newest first).
- **Group** — optionally group the grid by color flag (or by star rating, in stars mode).
- **Filter** — by filename, flag/rating, or comments.
- **Copy filenames** — export the current (filtered) selection as a filename list to **Copy to clipboard** or **Download** as a file: a plain `.txt` list (paste into Lightroom's Filename filter, Capture One, Photo Mechanic) or a `.csv` review sheet with one row per photo (`filename, rating, flag, likes, comments`). Choose the separator, optionally strip extensions (so `IMG_1234` matches the RAW too), and optionally fold in every photo from nested sub-galleries.
- **Move a photo** — drag a thumbnail onto a sub-gallery card or a folder in the left tree, or use the tile's **kebab → "Move to gallery…"** picker. Moves show a toast with **Undo**.
- **Select multiple** — the sidebar **Select** button turns on multi-select (Shift-click for a range, ⌘/Ctrl-A for all). With photos selected you can **rename** them in bulk, **move** or **delete** the selection, or **save it as a collection**. **Batch rename** offers three modes — sequential numbering (e.g. `Wedding-001`), find & replace, or add a prefix/suffix — with a live preview; file extensions are always kept.
- **Header & cover** — set a **header image** (the strip atop the gallery) and a **cover image** (the thumbnail shown on cards).

## Nesting & reparenting galleries

You can rearrange the whole tree by dragging:

- Drag a gallery **onto another** to nest it inside.
- Drag it onto the **"Drop here to move to top level"** strip above the grid to un-nest it.
- Dragging is **always on** in **All Galleries** — drag cover cards onto each other or onto a folder in the left tree; every move shows an **Undo** toast. (On touch devices, use the tile's **kebab → "Move to gallery…"** picker instead.)

Nesting is **unlimited**. The only thing blocked is moving a gallery into itself or one of its own descendants.

## Deleting

Galleries and photos are **soft-deleted** (recoverable at the data level, hidden from the UI). Deleting a gallery **cascades to its entire sub-tree**.

---

Next: **[[Sharing and Access]]** — get the gallery in front of your client.
