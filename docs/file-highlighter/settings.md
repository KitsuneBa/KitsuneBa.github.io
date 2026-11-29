---
sidebar_label: Customization & Controls
---

# Customization & Controls

The **File Highlighter** window brings asset activity tracking, highlight timing, and folder styling into a unified interface without cluttering your Unity workspace.

---

## Activity & History Views

When new files are imported, moved, or removed, the main view lists all active items:

- **Item Hierarchy:** Displays folders and files with visual indentation lines showing the exact project folder tree.
- **Ping & Explorer:** Click **Ping** to focus the item in the Project window, or click **Explorer** to open its folder in Windows File Explorer.
- **Status Tags:** Displays green `ADD` tags for newly imported files and red `DEL` tags for removed assets.
- **Footer Bar:** Shows live counts for added and deleted items alongside **Hide | History | Settings**.
- **Compact Idle State:** When there is no recent activity and the floating window is unfocused, it shrinks cleanly to a slim `No recent file activity.` bar.

### History View
Click **History** in the footer to browse persistent import/delete records saved to `ProjectSettings/KitsuneBa_FileHighlighter_History.json`:

- **Filter Tabs & Search:** Filter by **All**, **Add**, or **Del**, search by path/filename, **Ping** or reveal in **Explorer**, and spot moved/deleted assets marked with **`[Missing]`**.
- **History Limit:** Configure max stored entries inside Settings (defaults to `100`, or set to `0` to turn history recording off).

---

## Settings View

Click the **Settings** button in the footer to open configuration panels:

### Highlight Options
- **Duration:** Adjust how many seconds highlights stay visible before fading out.
- **Add Color / Delete Color:** Choose signature highlight colors for imported and deleted assets.
- **Auto-Open Window on Import:** Toggle whether the File Highlighter window pops open automatically when assets are imported (off by default).
- **Max History Entries:** Configure the persistent History capacity (`100` by default, `0 = Off`).
- **Reset:** Restore default highlight durations and colors.

### Folder Color Studio
- **Target Folders:** Shows the folders currently selected in the Project window.
- **Quick Palette:** Click any of the **12 signature presets** (`Purple (Signature)`, `Red`, `Orange`, `Yellow`, `Lime`, `Green`, `Cyan`, `Sky Blue`, `Royal Blue`, `Pink`, `Rose`, `Silver`) to instantly style selected folders.
- **Custom Color & Badges:** Use **Custom Color...** for hex tones, or **Set Badge...** to enter text tags like `FOX`, `TEX`, `MAT`, or `ANIM`.
- **Apply to Subfolders:** Toggle whether child folders inherit the selected folder styling automatically. Style settings are saved in `ProjectSettings/KitsuneBa_FolderPainter.json` for easy Git team sharing.

### Colored Folders Management
- **Search Filter:** Filter your styled folders by path name.
- **Quick Ping:** Click any folder row in the list to highlight it directly in the Project window.
- **Subfolder Toggle:** Enable or disable subfolder inheritance per folder.
- **Clear All:** Reset all folder color customizations with a safety confirmation prompt.

### Display Settings
- **Tint Folder Icons:** Toggle folder icon coloring and adjust tint opacity.
- **Row Background Tint:** Toggle full row background tinting and set opacity.
- **Accent Stripe:** Toggle left accent stripe and configure stripe thickness.
- **Badges:** Toggle text badge pills on styled folders.
