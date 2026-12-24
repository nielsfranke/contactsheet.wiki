# Galleries and Organizing

Everything you deliver lives in a **gallery**. Galleries can hold photos, videos, and other galleries (sub-galleries) — nested as deep as you like.

## Creating a gallery

From **All galleries**, click **New gallery**:

- Give it a **title**.
- Pick a **mode** — **Showcase** (a polished, view-only gallery) or **Review** (a feedback space). You can change this later and even set which mode the client view *starts* in. See **[[Client Review and Feedback]]**.
- Choose **Create** or **Create & Open**.

![Create-gallery dialog: a title and a Showcase/Review mode choice](screenshots/03-new-gallery-dialog.jpg)

Everything else (look, downloads, passwords, watermarks…) is configured afterward in the gallery's **Settings** — see **[[Branding and Settings]]**.

### Sub-galleries

Inside a gallery's admin view, click **Create sub-gallery** in the **Sub-galleries** section (or **New sub-gallery** in the sidebar's **More actions** menu — a gallery with photos but no sub-galleries doesn't show the section). A new sub-gallery **inherits its parent's look & behaviour**, so a multi-part delivery stays consistent. New top-level galleries instead start from your **mode presets** (Settings → Gallery defaults).

#### Sub-gallery templates (per mode)

A folder can carry its own template for each mode — set them under the folder's **Settings → General → "Sub-gallery defaults"**. New sub-galleries created inside it start from the template that matches **their** mode, so one customer folder can mix Review sub-galleries ("Work in progress") and Showcase sub-galleries ("Final delivery") without styling each one by hand.

- Templates are **inherited down the whole tree**, so a template set on the customer folder also applies inside its sub-folders.
- Create a sub-gallery in a **different mode than its parent** and it starts from the standard preset for that mode (or the folder's own template for it) — not from the parent's wrong-mode look. Job-level settings — client upload, approval and the expiry date — still come from the parent.
- **"Apply to all sub-galleries"** (the footer button in gallery settings) pushes the current look & behaviour — look, review features, downloads, client upload and expiry — to **every nested level**, not just the direct children. It asks first, naming how many sub-galleries will be overwritten. It deliberately **does not apply** the **mode** (so a folder can keep mixed Review and Showcase children), the **password**, or **"Allow large files"** — those stay per gallery.

## The gallery library

**All galleries** is your home view:

- The **left rail** is the full gallery tree — your "where am I". Filter it, expand folders, or add a sub-gallery right from a row.
- The **overview** shows your top-level galleries. Clicking any of them opens its **gallery page**: a folder (sub-galleries but no photos of its own) leads with its sub-galleries, a gallery with photos leads with the photo grid and lists any sub-galleries below it.
- **Pinned** galleries (**Pin to top** on a tile or row) sit on a shelf above the main list, from anywhere in the tree. A pinned gallery shows only there, not again in the list below.
- **Sort** by **Date**, **Name**, **Photos** or **Activity**; click the active sort again to reverse it. Folder counts and the Photos sort include everything in the folder's sub-galleries.
- **View** — on larger screens, switch between a **grid** of covers, a dense **compact** grid, or **list** rows from the toolbar. Phones have their own grid / list toggle. A gallery page's sub-galleries follow the same choice. Both are also in **Settings → Workspace**.
- **Folder mosaic** — a folder without a cover of its own shows up to four of its sub-galleries' covers instead of a plain name tile (switchable in **Settings → Workspace**).
- **All photos** — the tab next to *Galleries* browses every photo across your library (filter by name or keyword, or search by content when the optional content search is on — see **[[Self-Hosting and Deployment]]**); clicking one opens it in its gallery.

![All galleries: the gallery tree on the left, cover tiles with "New" markers and a folder mosaic](screenshots/02-admin-galleries.jpg)

![The same overview as list rows](screenshots/15-overview-list.jpg)

### New client activity

Galleries where a client has done something since you last opened them are marked **New** — on overview tiles and list rows, and with a dot in the sidebar tree. That covers flags, ratings, likes, votes, comments, annotations, uploads, downloads and collections (not plain views); a folder lights up when any of its sub-galleries does. Opening the gallery clears the mark. The **Activity** sort puts the galleries with the most recent client activity first.

### The gallery page

The heading of each gallery page shows its name and subtitle plus small **chips** for its mode, a password, the expiry date and — for review galleries — the review progress (e.g. *12 of 40 reviewed*, counting photos with any client feedback). Each chip opens the setting behind it (or **Insights**, for the progress chip). **Preview** opens the client view in a new tab; **Share** opens the share-link dialog.

## Uploading photos & video

Open a gallery and **drag files or folders onto the page**, or click **Upload files** (once a gallery has photos, the upload panel shrinks to a one-line bar; **Add files** in the sidebar works too). Progress is shown while images are processed into thumbnails and previews in the background.

![A gallery's admin view: per-gallery sidebar beside the photo grid and upload zone](screenshots/04-admin-gallery.jpg)

**Photos** — JPEG, PNG, WebP, **TIFF**, **PSD**, and **camera RAW** (CR2, CR3, NEF, ARW, RAF, ORF, RW2, DNG, and more) are all accepted. Your original files are stored and downloaded untouched; the gallery, lightbox, and ZIP exports use fast JPEG previews generated on upload. A few deliberate limits keep the app lean on a modest self-hosted box:

- **RAW** is previewed from the **camera's embedded JPEG** — no slow demosaic and no heavyweight RAW engine baked into the image. Modern cameras embed a full-resolution preview; some older compacts embed only a small one, so their preview is lower-res. The original RAW always downloads in full.
- **PSD** shows its flattened composite — save with *Maximize Compatibility* in Photoshop so a preview is embedded; layers aren't read. 8- and 16-bit files (grayscale, RGB, CMYK) are previewed in full; anything else (e.g. 32-bit HDR, Lab) falls back to Photoshop's embedded thumbnail, or is kept as a download-only file without a preview. **PSB** (Photoshop large-document) uploads too; its preview comes from the small thumbnail embedded in the file header, so the tile is lower-res, and PSB files are skipped by content search.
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

- **Reorder** — with **Manual** sort active, drag thumbnails to set their order (paused while a filter or collection narrows the grid).
- **Sort** — by Manual, File name, Date added, or **Capture date** (EXIF `DateTimeOriginal`; photos without a capture date sort last), plus Rating in stars mode. The sort you pick is **remembered as your default** for the next gallery, and the client gallery starts from that same default — Capture date included, even when the gallery doesn't show EXIF to clients.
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
- Drag it onto the **"Drop here to move to top level"** strip above the overview to un-nest it.
- Dragging is **always on** — drag cover cards onto each other or onto a gallery in the left tree; every move shows an **Undo** toast. (On touch devices, where the drop strip is hidden, use **More actions → Move gallery** in the gallery's sidebar instead.)

Nesting is **unlimited**. The only thing blocked is moving a gallery into itself or one of its own descendants.

## Deleting

Deleted galleries and photos disappear at once, and their files can no longer be opened by a direct link either. The files wait in a trash folder on the server for 30 days before they are erased and the disk space is freed (`TRASH_RETENTION_DAYS`, see [[Self-Hosting and Deployment]]). There is no trash view in the app. Deleting a gallery **cascades to its entire sub-tree**. A photo whose processing failed shows *Failed*; its hover buttons let you **try again** or delete it.

---

Next: **[[Sharing and Access]]** — get the gallery in front of your client.
