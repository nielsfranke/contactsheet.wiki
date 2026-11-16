# Client Review and Feedback

ContactSheet galleries open in one of two **modes**. You pick a default per gallery and can set which mode the client view *starts* in.

## Showcase vs Review

| | **Showcase** | **Review** |
|---|---|---|
| Feel | Polished, view-only gallery | Feedback workspace |
| Layout | Full-bleed cover opener, your typography | Sidebar with tools + photo grid |
| Client actions | View, (optional) download | Flag, like, comment, build collections, (optional) upload |

Both modes can have downloads on or off. Switch modes and toggle features in the gallery's **Settings** (**Showcase** and **Review** tabs).

### Let clients switch to Review themselves

A Showcase gallery can optionally hand the switch to your clients: enable **"Let clients switch to Review"** in the gallery's Settings, right under the mode choice. The public gallery then shows a **Review photos** button beside the download button — clicking it flips the view into the full Review experience, with whichever feedback tools you enabled under the **Review** tab (which appears for Showcase galleries once the switch is on). **Back to showcase** in the sidebar returns to the polished view.

The client's choice sticks for their browser session and follows them into sub-galleries; the gallery itself stays a Showcase for everyone else. Off by default — and new galleries can start with it via the Showcase mode preset (**Settings → Gallery defaults**).

![Review mode: a tools sidebar beside the photo grid, where clients flag, like and comment](screenshots/09-collaboration-review.jpg)

## Review features

Each is a per-gallery toggle under **Settings → Review** (client uploads sit under **Settings → General** and work in both modes):

- **Color flags** — clients tag photos **Select** (green), **Reject** (red), **Maybe** (yellow) or **Favourite** (blue). Flagged photos can be filtered and grouped, and exported as a filename list.

  An instance-wide **Rating style** setting (Settings → Gallery defaults) decides what this toggle actually shows, everywhere — grid, lightbox, the filter/group/sort toolbar and team voting:
  - **Color flags** (default) — the four flags described above.
  - **Stars 1–5** — classic star ratings instead.
  - **Both** — the two side by side, Lightroom-style: flags for select/reject, stars for grading. Grid tiles stack the star picker above the flag dots on hover; filters offer flag *and* star chips that narrow together; grouping can bucket by either.

  The values are independent and switching is **non-destructive** — flags and stars are stored separately, so you can move between all three without losing review work.
- **Likes** — a per-photo heart; **one like per person** and toggleable (clients can un-like). The heart shows filled only for photos *they* liked.
- **Comments** — per-photo threaded notes.
- **Annotations** — clients draw a freehand mark straight on a photo, each carrying a written note; marks are numbered and linked to the comment list. Requires Comments.
- **Collections** — clients (and you) multi-select photos and save them as a **named set** (see below).
- **Client uploads** — let visitors add their own photos to the gallery (see below).

Clients are asked for a **reviewer name** the first time they act, so feedback is attributed. Feedback also appears **live** — comments, flags, likes, votes and new uploads show up in every open viewer in real time, without a refresh.

### Team voting

For galleries reviewed by several people, enable **team voting** (it builds on **Color flags**, so enable those too). Each reviewer flags independently under their own name, and a **Voting summary** aggregates everyone's picks — useful for agencies or couples choosing together. (With team voting on, the simple Likes heart is hidden in favour of the per-reviewer flags.)

## Collections (saved selections)

Turn on **Collections** to let a reviewer build named sets:

- Enter **Select** mode, click to toggle photos (shift-click for a range, Ctrl/Cmd+A for all visible).
- **Save as collection** with a name.
- Click a collection to **filter** the grid to it; **download** it; or **delete** it.

Collections work in both your admin in-gallery view and the client Review view.

## Client uploads

With **Client upload** enabled, gallery visitors can contribute photos (e.g. guests adding their own shots):

- Uploads appear **immediately, visible to everyone**, attributed to the uploader's reviewer name.
- Prefer to vet them first? Turn on **Require approval** (nested under Client upload in **Settings → General**): uploads then land in an **approval queue**, hidden from the public until you approve them. A banner above the admin grid shows how many are pending, and each pending photo has **Approve** / **Reject** on hover.
- Client uploads get much tighter limits than your own: **JPEG, PNG and WebP** only, **25 MB** per file, **250 MB** and **50 files** per request, and **50 megapixels** per photo. The visitor's file picker only offers what the gallery accepts, and a large selection is split into requests automatically.
- **Allow large files** (nested under Client upload) lifts those guest limits for that gallery: PSD, PSB and TIFF are accepted, files may be as large as on your own upload (300 MB photos, 8 GB PSD/PSB/TIFF), there's no per-request total, and the resolution ceiling rises to the admin 250 MP — for retouchers or second shooters handing in originals. Camera RAW and video stay photographer-only. It's off by default, applies to **this gallery only** (never copied to sub-galleries), and is best paired with a gallery password.
- Every client upload must leave **5 GB free** on the server's storage; otherwise it's refused with an "out of storage space" message, so visitors can never fill the disk. Uploads to a locked, expired or upload-disabled gallery, or larger than the gallery allows, are refused before anything is written.
- Without moderation, uploads are public on arrival, so only enable that where you trust the audience; you can always delete unwanted photos.

## The lightbox

Clicking a photo opens the full-screen viewer:

- **Arrow keys / swipe** to navigate, **Esc** to close (touch gestures: swipe sideways to move, swipe down to dismiss).
- **EXIF** and **IPTC** metadata panels (only when **EXIF capture data** / **IPTC metadata** is on under the gallery's **Settings → Look → Show file information** — otherwise the data, including any GPS location, isn't sent to the client at all), **comments** & **annotations** (in Review/admin), **download** (when enabled), and a **full-screen** toggle.
- Opening the **comment panel** also reveals any pen marks on the photo, numbered against their comment rows; closing hides them again. (The eye toggle still works on its own.)
- The backdrop tone (dimmed / black / white / frosted) is set instance-wide in **Settings → Gallery defaults**.

### Zooming in

- **Desktop** — a zoom control (magnifier, slider, live percentage) sits at the right end of the bottom toolbar, in **Review** galleries (including the client review-switch) and your admin gallery view. Never in Showcase, so a presentation stays a presentation. The mouse wheel / trackpad zooms at the cursor, dragging pans the zoomed photo, and the arrow keys always change the photo rather than the zoom. **Annotating while zoomed works** — the pen takes over the drag, wheel and slider keep zooming, and strokes land exactly where you draw them.
- **Phones & tablets** — pinch and double-tap to zoom, always available, independent of the desktop control.
- Zooming uses the gallery's **preview renditions**, never the original file — so it can't be used to bypass download settings or a watermark.
- Switch the control off, or cap how far it goes, under **Settings → Gallery defaults → Viewing**. See **[[Branding and Settings]]**.

![The review lightbox: flags and stars, a freehand annotation with its comment, and the zoom slider](screenshots/14-review-lightbox.jpg)

![The full-screen lightbox with navigation, metadata and download controls](screenshots/06-lightbox.jpg)

## Downloads & ZIP export

Enable **Downloads** in the gallery settings to let clients save photos:

- A **download button** appears on each photo (on hover) and in the lightbox.
- **Download all** streams a ZIP **on the fly** — the download starts immediately, with a real browser progress bar and no "preparing…" wait.
- If a filter or a collection is active, the download is scoped to exactly those photos.
- In a folder, the client can include its sub-galleries — but only those they could open and download on their own (no password, downloads on, no watermark, not expired). Photos still awaiting your approval are never included.

Originals are never watermarked, so a **watermark** also switches off original downloads: while one is active, the download buttons are hidden and single-photo and ZIP downloads are refused, even with Downloads on. See **[[Branding and Settings]]**.

## Insights & analytics

See how a shoot is landing. Each gallery's toolbar has an **Insights** button with two tabs — **Analytics** (charts) and **Activity** (the raw event log) — and there's an instance-wide rollup under **Analytics** in the admin sidebar.

- **One time window for everything:** pick **7 / 30 / 90 days** and every tile, chart and table follows it. Each stat tile shows the trend against the equally long period before (e.g. `+40 %`, `−12 %`, `new`).
- **Charts:** views, downloads, and **engagement over time** (flags, likes, ratings, votes, comments and annotations per day).
- **Top photos** and (instance-wide) **busiest galleries**, ranked by engagement.
- **Reviewers** — who flagged, rated, liked, voted, commented or uploaded how much, and when they were last active. Anonymous activity (guest views, shared flags without a name, your own actions) isn't listed.
- **Review status** (per gallery) — how many photos carry any client mark, the flag split, the star histogram, photos with likes or comments, and how many team voters took part. This is a snapshot of the photos as they are now, so a flag that was set and cleared again doesn't count.
- **No extra tracking** — it's a read-only view over activity that's already recorded.
- **Views** only appear when **activity IP logging** is enabled (Settings → System → General); otherwise the dashboard says so rather than showing a misleading zero. Everything else (downloads, engagement) is always available.

![The analytics dashboard: stat tiles with trends, charts over time, busiest galleries and reviewers](screenshots/13-analytics.jpg)

---

Next: **[[Branding and Settings]]** — make it look like *your* studio.
