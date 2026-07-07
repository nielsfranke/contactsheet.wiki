# Lightroom plugin

Publish selected photos **straight from Lightroom Classic** into a ContactSheet gallery, and pull your clients' picks (color flags and star ratings) **back into your catalog** — no export-to-folder, no manual upload.

> **macOS and Windows** (one Lua codebase). It's an independent, MIT-licensed add-on in its own repository: **[contactsheet-lightroom](https://github.com/nielsfranke/contactsheet-lightroom)**.

## What it does

- **Export to a gallery** from *File → Export*, using Lightroom's normal render pipeline (RAW → JPEG/TIFF, resize, sharpening, watermark — all from your export settings).
- **Publish Service** — ContactSheet also appears under *Publish Services*. Each published collection maps to a gallery; re-publishing an edited photo replaces it (no duplicates), and removing a photo from the collection deletes it from ContactSheet.
- **Pick or create a gallery** right in the dialog — a searchable list with a live name filter; create a gallery or sub-gallery (*Showcase* or *Review* mode) without leaving it.
- **Choose what happens on re-export** — when a filename already exists in the gallery, keep both (rename), replace it in place, or skip it. See below.
- **Read client picks back** — bring your clients' **color flags** and **star ratings** from ContactSheet into Lightroom as **color labels** and **ratings**. See below.
- Authenticates with a **personal access token**, so your admin password is never shared.

## Setup

1. **In ContactSheet:** *Settings → API tokens → Create token*. Grant the permissions you need:
   - *Read galleries* + *Upload images* — to send photos.
   - *Read client picks* — to read flags/ratings back into Lightroom.

   Copy the `cs_pat_…` secret (shown once).
2. **Install the plugin:** download the latest `ContactSheet-<version>.lrplugin.zip` from the plugin's **[releases](https://github.com/nielsfranke/contactsheet-lightroom/releases)**, unzip it, and in Lightroom go to *File → Plug-in Manager → Add* and point it at the `ContactSheet.lrplugin` folder. (On macOS you may first need `xattr -dr com.apple.quarantine ContactSheet.lrplugin`.)
3. **Connect:** select photos → *File → Export* → choose **ContactSheet** as the *Export To* target. In the ContactSheet panel, enter your **Instance URL** and **token**, then click **Choose or create gallery…** to set the destination. Then set your File Settings / Image Sizing and **Export**.

You can save that as an Export preset, or add ContactSheet as a **Publish Service** for repeat use.

## Re-exporting the same photos

When you export photos whose filenames already exist in the destination gallery — a second, edited pass, say — the **If a photo exists** option in the ContactSheet export panel decides what happens:

- **Keep both** *(default)* — the new version is uploaded alongside the existing photo, renamed (e.g. `_v2`).
- **Replace** — the existing photo is overwritten in place. Its client picks, comments and any gallery cover stay attached to it.
- **Skip** — the existing photo is left untouched and the new render isn't uploaded.

Only files whose names actually collide are affected; everything else uploads normally. This applies to the **Export** path — the Publish Service already avoids duplicates on its own. Requires a ContactSheet server **v1.6.6 or newer**; against an older server the plugin simply adds the photos as before.

## Reading client picks back into Lightroom

After your client has flagged or rated photos in ContactSheet, bring those picks back into your catalog: **color flag → Lightroom color label**, **star rating → Lightroom rating**. It's non-destructive — a photo is only touched where the client actually set a value, and your own labels and ratings are never cleared.

Your token needs the **Read galleries** + **Read client picks** permissions.

There are two commands under *Library → Plug-in Extras*. Pick the one that matches how the gallery was made:

### Sync client picks from ContactSheet
For galleries you **published** through the Publish Service. Photos are matched exactly by the ID stored when they were published, so there's nothing to configure — just run it and every published collection is synced.

### Import client picks from a gallery…
For galleries you created with the plain **Export** target, or on the web — these have no publish mapping, so they're matched by **filename** instead.

1. In the Library grid, **select the photos** you want to update (or select all).
2. Run *Library → Plug-in Extras → **Import client picks from a gallery…***
3. The first time, enter your **Instance URL** and **token**.
4. **Pick the gallery** from the list and click **Select**.

   ![Choosing the ContactSheet gallery to import picks from](screenshots/lightroom-import-picker.jpg)

5. A summary tells you how many photos were updated (and how many had no match).

   ![Import summary showing how many photos were updated](screenshots/lightroom-import-result.jpg)

Matching ignores the file extension and case, so `IMG_1234.jpg` in ContactSheet matches `IMG_1234.CR3` in your catalog. If the **same base filename** appears on more than one photo — on either side — that photo is skipped rather than guessed, so unique filenames give the cleanest result.

---

Full setup, usage, and build instructions are in the **[plugin README](https://github.com/nielsfranke/contactsheet-lightroom#readme)**. Reading picks back requires a ContactSheet server **v1.4.2 or newer**.
