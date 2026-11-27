# 🌿 Obsaura — Nature Journal

> Log what you see in nature. Save it as a file. Pick up where you left off.

**Live:** https://project-zero-lab.github.io/obsaura/

**Built by:** Arpita Yadav · Project Zero

## What it does
- Keeps one or more **profiles** (a name is all you need) — for yourself, a family, a club or a class
- Logs sightings with five guided questions: species, date & time, behaviour, close observation, habitat & weather
- Adds a picture three ways: an **auto illustration** matched to the kind of species (bird, tree, insect, reptile, fish, flower… a category picture, not an exact portrait), a **photo**, or a **sketch pad**
- Shows each sighting as a colour-coded card; search appears once you have a few
- Lets you edit or delete any sighting or profile

## How to use
1. Open the link, enter your name, tap **Start My Journal**
2. Log a sighting: pick a picture type, answer the questions, tap **Save Observation**
3. Before you leave, tap **💾** — it downloads `obsaura-<name>-<date>.json`
4. Next visit, tap **📂** (or drag the file onto the page) to carry on

The 💾 button pulses while you have unsaved changes, and the browser warns you before closing the tab.

## Saving & loading
- **Your data stays on your device.** Nothing is uploaded; it lives in the file you save (the browser also keeps an automatic copy, which clearing browser data would remove).
- **Loading merges, never duplicates.** Load the same file twice safely, or load several people's files onto one device. If a sighting differs, the most recently edited version wins.
- **Deletions are remembered**, so an older file won't bring deleted items back.
- **Deleting a profile** removes its sightings from the page; a file you saved earlier is untouched.
- Files are JSON so photos, sketches, emoji and multi-line notes survive intact. Invalid files are rejected safely. Try `sample-session.json`.

<details>
<summary>File format (schema 1)</summary>

```json
{
  "app": "obsaura", "schema": 1, "savedAt": "ISO-8601", "activeProfileId": "...",
  "profiles": [{
    "id": "", "name": "", "bio": "", "emoji": "", "color": "", "photo": "", "updatedAt": "",
    "entries": [{ "id": "", "species": "", "datetime": "", "behavior": "",
                  "observation": "", "habitat": "", "image": "", "mediaType": "drawing|photo|sketch", "updatedAt": "" }]
  }],
  "removed": { "profiles": [], "entries": [] }
}
```
</details>

