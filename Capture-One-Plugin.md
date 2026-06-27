# Capture One plugin

Publish selected variants **straight from Capture One** into a ContactSheet gallery — no export-to-folder, no manual upload. Capture One renders per your export recipe; the plugin uploads them to your instance.

> **macOS only** (Capture One's plugin SDK is per-platform). It's an independent, MIT-licensed add-on in its own repository: **[contactsheet-captureone](https://github.com/nielsfranke/contactsheet-captureone)**.

## What it does

- **Pick or create a gallery** right in the Publish dialog — *Showcase* or *Review* mode for new ones.
- **Editable export recipes** — define several “ContactSheet: …” Publish actions, each with its own *Format & Size* recipe and destination gallery (e.g. full-res to a client gallery, a 2000 px web preview to a review gallery).
- Authenticates with a **personal access token**, so your admin password is never shared.

## Setup

1. **In ContactSheet:** *Settings → API tokens → Create token* with the *galleries* and *image upload* permissions, and copy the `cs_pat_…` secret.
2. **Install the plugin:** download the latest `ContactSheet.coplugin.zip` from the plugin's **[releases](https://github.com/nielsfranke/contactsheet-captureone/releases)**, unzip it, and copy `ContactSheet.coplugin` into `~/Library/Application Support/Capture One/Plug-ins/`. Restart Capture One.
3. **Connect:** in *Capture One → Preferences → Plugins → ContactSheet*, enter your instance URL and the token, then **Load galleries**.

Then select photos → **Publish → “Upload to ContactSheet”** (or a recipe).

Full setup, usage, and build instructions are in the **[plugin README](https://github.com/nielsfranke/contactsheet-captureone#readme)**.
