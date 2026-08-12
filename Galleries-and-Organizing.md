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

Inside a gallery's admin view, use the **Sub-Galleries** section to create a child gallery. A new sub-gallery **inherits its parent's look & behaviour**, so a multi-part delivery stays consistent. New top-level galleries instead start from your **mode presets** (Settings → Gallery Defaults).

#### Sub-gallery templates (per mode)

A folder can carry its own template for each mode — set them under the folder's **Settings → General → "Sub-gallery defaults"**. New sub-galleries created inside it start from the template that matches **their** mode, so one customer folder can mix Review sub-galleries ("Work in progress") and Showcase sub-galleries ("Final delivery") without styling each one by hand.

- Templates are **inherited down the whole tree**, so a template set on the customer folder also applies inside its sub-folders.
- Create a sub-gallery in a **different mode than its parent** and it starts from the standard preset for that mode (or the folder's own template for it) — not from the parent's wrong-mode look.
- **"Apply to all sub-galleries"** (the footer button in gallery settings) pushes the current look & behaviour to **every nested level**, not just the direct children. It deliberately **does not change any sub-gallery's mode**, so a folder can keep mixed Review and Showcase children.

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
- **PSD** shows its flattened composite — save with *Maximize Compatibility* in Photoshop so a preview is embedded; layers aren't read. **PSB** (Photoshop large-document) uploads too; its preview comes from the small thumbnail embedded in the file header, so the tile is lower-res, and PSB files are skipped by content search.
- **Size limits:** **300 MB** per regular photo, and **8 GB** for Photoshop `.psd`/`.psb` and TIFF working files. Both are configurable — but a reverse proxy in front of the app must allow the same, see **[[Self-Hosting and Deployment]]**. Unrecognized files are rejected with a clear message.
- **Resolution limit:** up to **250 megapixels** per photo — enough for high-end medium format (Phase One 150 MP, GFX 100) and large panorama stitches. Larger files are rejected instead of producing a broken thumbnail.
- **Colour is managed.** Previews are converted to sRGB and tagged, so wide-gamut originals (Adobe RGB, ProPhoto, Display-P3) display with correct, saturated colour instead of looking washed out. Your originals are never altered.
- **Content search**, when enabled, indexes these formats too — for RAW it uses the same embedded preview.

**Large folders** upload fine. A big drag-and-drop batch (hundreds of files, many GB) is automatically split into byte-bounded parts that upload one after another, so it stays under any realistic proxy limit — no proxy reconfiguration needed. Photos appear in waves as each part completes, and if a later part fails the earlier ones are kept: the toast tells you how many landed so you can retry only the rest.

**Video** is supported with **no transcoding** — files are stored and streamed as-is:

- Accepted: **MP4, MOV, WebM**, up to **2 GB**.
- Browsers play H.264/VP9 natively. **H.265/HEVC and ProRes will upload but may not play in-browser** (a limitation of not transcoding).
- Video tiles show a play badge; the grid uses the first frame as a poster.

### Duplicate filenames

Upload a file whose name already exists in that gallery and ContactSheet asks how to proceed instead of silently adding a second copy. Choose once for the whole batch, or expand the list and decide per file:

- **Replace** — overwrite the existing photo in place. Its comments, ratings, flags, likes, collection membership and position are kept, and a gallery cover pinned to that photo **follows the new version** automatically. (The gallery *header* is a frozen copy and stays manual.)
- **Keep both** — the new file is uploaded alongside, renamed `_v2` / `_v3`.
- **Skip** — don't upload those files.

Third-party clients that upload via an API token (the Lightroom and Capture One plugins) are unaffected — they keep appending as before.

## Organizing photos

Inside a gallery:

- **Reorder** — with **Manual** sort active, drag thumbnails to set their order.
- **Sort** — by Manual, File Name, Date Added, or **Capture Date** (EXIF `DateTimeOriginal`; photos without a capture date sort last). The sort you pick is **remembered as your default** for the next gallery, and the client gallery starts from that same default (the **All Galleries** overview sorts by date, newest first).
- **Group** — optionally group the grid by color flag (or by star rating, in stars mode).
- **Filter** — by filename, flag/rating, or comments.
- **Copy filenames** — export the current (filtered) selection as a filename list to **Copy to clipboard** or **Download** as a file: a plain `.txt` list (paste into Lightroom's Filename filter, Capture One, Photo Mechanic) or a `.csv` review sheet with one row per photo (`filename, rating, flag, likes, comments`). Choose the separator, optionally strip extensions (so `IMG_1234` matches the RAW too), and optionally fold in every photo from nested sub-galleries.
- **Move a photo** — drag a thumbnail onto a sub-gallery card or a folder in the left tree, or use the tile's **kebab → "Move to gallery…"** picker. Moves show a toast with **Undo**.
- **Select multiple** — the sidebar **Select** button turns on multi-select (Shift-click for a range, ⌘/Ctrl-A for all). With photos selected you can **rename** them in bulk, **move** or **delete** the selection, or **save it as a collection**. **Batch rename** offers three modes — sequential numbering (e.g. `Wedding-001`), find & replace, or add a prefix/suffix — with a live preview; file extensions are always kept.
- **Header & cover** — set a **header image** (the opener atop the gallery) and a **cover image** (the thumbnail shown on cards). See below.

### Header & cover images

- **From your computer** — drag a file onto the drop zone in the *Edit header image* / *Cover image* dialog, or click to pick one. Up to **100 MB**, so a full-resolution developed JPEG can go in directly without shrinking it first; it's re-encoded to a bounded 3840 px JPEG on save, so it costs almost nothing on disk. (Behind a reverse proxy, that route needs a ≥ 100 MB body limit — see **[[Self-Hosting and Deployment]]**.)
- **From a photo already in the gallery** — use the photo's **"Set as header/cover"** action, or the cover dialog's **"choose a photo from this gallery"** grid. The drop zone is for files from your computer; dragging a gallery photo onto it just tells you to use those actions instead.
- **Focus point** — click the header image to place the red focus dot, so the important part stays in frame when the banner is cropped.
- **No header set?** You can have ContactSheet fill one in automatically from the gallery's own photos — off by default, see **[[Branding and Settings]]**. With it on, the gallery detail page shows the same banner your client sees, badged **"Auto-picked"**, so you can tell at a glance whether the automatic pick landed well. Setting one by hand overrides it.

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
