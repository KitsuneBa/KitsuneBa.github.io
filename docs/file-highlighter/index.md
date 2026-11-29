---
sidebar_label: Overview & Usage
---

# File Highlighter

**File Highlighter** combines real-time asset tracking with native folder styling directly in the Unity **Project Window**.

It highlights newly imported, moved, and deleted files so you never lose track of unpacked package contents, while allowing you to color-code project folders with custom tints, accent stripes, and text badges to keep large projects organized.

---

## How It Works

1. **Import Tracking:** Whenever you import a package, move assets, or delete files, File Highlighter tracks affected items and highlights them in the Project window with smooth fade-out timers.
2. **Folder Styling:** Right-click any folder or selection of folders in the Project window to apply color presets, set custom hex tones, assign badges, or toggle subfolder color inheritance.
3. **Companion Window:** Access recent import activity and the Folder Color Studio from a single window via:
   **Tools -> KitsuneBa's Tools -> File Highlighter**

---

## Key Features

- **Project Window Overlays:** Highlights newly imported files and their parent folder chain so you can trace files from `Assets/` down to the exact asset.
- **Persistent Activity History:** Tracks file additions, moves, and deletions in `ProjectSettings/KitsuneBa_FileHighlighter_History.json` (up to `100` entries by default, configurable or `0 = Off`) with `All` / `Add` / `Del` filters and `[Missing]` indicators.
- **Native Folder Painter:** Style folders with background tints, accent stripes, custom icons, and text badges directly in Unity. Folder colors save to `ProjectSettings/KitsuneBa_FolderPainter.json` so teams can commit them to Git.
- **Context Menu Presets & Custom Styling:** Right-click folders in the Project window to apply any of **12 signature presets** (`Purple (Signature)`, `Red`, `Orange`, `Yellow`, `Lime`, `Green`, `Cyan`, `Sky Blue`, `Royal Blue`, `Pink`, `Rose`, `Silver`), choose **Custom Color...**, **Set Badge...**, **Toggle Subfolder Inheritance**, or **Remove Color**.
- **Click-to-Ping Navigation:** Click any item row or its **Ping** / **Explorer** button in the File Highlighter window to locate the asset in Unity or Windows File Explorer.
- **Hover-to-Pause & Auto-Shrink Bar:** Hovering over the File Highlighter window pauses fade-out timers. When empty and unfocused, floating windows automatically compact into a minimal idle bar (`No recent file activity.`).
- **Subfolder Inheritance:** Choose whether subfolders automatically inherit their parent folder color or keep their own distinct styling.
