# 📦 Eisenhower Tasks (Single‑File App)

A fast, local‑first **Eisenhower Matrix** task manager that runs entirely in your browser. No backend, no build step — **one `index.html`** does it all.

* 🧭 Quadrants: **Do / Delegate / Schedule / Eliminate**
* 🖱️ Drag‑and‑drop between quadrants
* 🔎 Instant search (title or tag)
* ⌨️ Keyboard shortcuts for speed
* 💾 LocalStorage persistence (offline‑ready)
* 🌓 Light/Dark themes
* 📤 Export / 📥 Import JSON backup


## 📸 Screenshots

### Light

![Light](Screenshot1.png)

### Dark

![Dark](Screenshot2.png)

## 🚀 Quick Start

```text
Eisenhower Tasks/
└─ index.html
├─ Screenshot1.png
└─ Screenshot2.png
```

1. Open `index.html` in your browser.
2. Add a task from the toolbar (title, optional due date/estimate/tag, quadrant).
3. Drag tasks between quadrants or use shortcuts.
4. Export JSON for backup; Import to restore.

> Everything stays on your device (LocalStorage). Works offline.

## ✨ Features

* **Four Quadrants** with live counters:

  * 🔴 **Do** (Urgent + Important)
  * 🟠 **Delegate** (Urgent, Not Important)
  * 🟢 **Schedule** (Not Urgent, Important)
  * 🔵 **Eliminate** (Not Urgent, Not Important)
* **Task chips**: due date, estimate (minutes), tag, urgency/importance
* **Inline actions**: edit title ✏️, delete 🗑️, mark done ✅
* **Sort**: done items sink; then by due date, then creation time
* **Theme memory**: your theme choice is remembered

## ⌨️ Shortcuts

* `N` — Focus the **New task** field
* `/` — Focus **Search**
* `Enter` — **Add** (when typing in New task)
* `Delete` — Delete **selected** task
* `U` / `I` — Toggle **Urgent** / **Important** on selected task
* `1` `2` `3` `4` — Move selected task to **Do / Delegate / Schedule / Eliminate**

> Click a task to **select** it. Drag‑and‑drop also works.


## 🧠 How It Works

* Data is stored under the LocalStorage key `ematrix_v1`.
* Each task uses this shape:

```json
{
  "id": "k3f9q1",
  "title": "Finish portfolio case study",
  "urgent": true,
  "important": true,
  "done": false,
  "tag": "work",
  "due": "2025-08-15",
  "est": 45,
  "created": 1691664000000
}
```

## 📤 Export / 📥 Import

* **Export JSON** generates `eisenhower-tasks.json` with your current tasks.
* **Import JSON** accepts the same structure and replaces the current data.

> Tip: keep your data in Git (private repo) by committing the exported JSON.


## 🧰 Tech

* Vanilla **HTML / CSS / JavaScript**
* **Single file**, no external libraries
* LocalStorage API

## 🪲 Known Limitations

* Private/Incognito windows may restrict LocalStorage.
* Clearing browser data will remove tasks (export before wiping).

---

## 📄 License

MIT — use, fork, and modify freely.
