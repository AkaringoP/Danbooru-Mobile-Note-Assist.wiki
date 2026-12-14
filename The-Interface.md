## The floating button

The 📝 button in the bottom-right corner is the script's only entry point.

| Gesture | What it does |
|---|---|
| **Single tap** | Opens the [arc menu](#the-arc-menu). |
| **Double-tap** (within about 0.3 s) | Turns editing on (in the Edit view) or off. The icon is 📝 when idle, ✏️ in the Edit view and 🎨 in the Embed view. If the first tap had started to open the arc menu, it closes again. |
| **Long-press** (about 1 s) | Enters drag-to-reposition mode. See [Moving the floating button](#moving-the-floating-button). |

The menu opens on every single tap without waiting, and a quick second tap cancels it. So a fast double-tap works as a toggle when you don't need the menu.

### What the button tells you

| Look | Meaning |
|---|---|
| 📝 | Idle. The script is doing nothing on the page. |
| ✏️ | Editing is on, in the Edit view. |
| 🎨 | Editing is on, in the Embed view. |
| **Orange glow, rippled edge, number badge** | You have unsent changes. The number is exactly how many changes ✓ Confirm would send. Nothing has reached the server yet. |
| ⏳ | Sending. The page is locked until the requests finish. |
| **Green glow** | Everything was sent. The page reloads a moment later. |
| Solid orange, enlarged | Drag-to-reposition mode. |

### When the button hides

- **While a note popover is open.** The popover's buttons sit in the same corner on a phone, so the floating button gets out of the way.
- **While you type in any text field on the page** (comment form, tag editor, and so on). It returns shortly after the field loses focus.
- **While Danbooru's own note tool is active** (its `Translate` mode or a note edit dialog). The two editors don't run at the same time. Close the native tool and the button returns.
- **While a window of [Danbooru Personal Favorite Pages](https://github.com/AkaringoP/Danbooru-Personal-Favorite-Pages) is open** (its quick panel or one of its dialogs), if you use that script too. The button would sit on top of the panel's own controls. It returns when the window closes.

## The arc menu

Tap the floating button once to open a three-item arc:

<!-- SCREENSHOT (replace the two-item one): 01-arc-menu.png -->

- **✏️ Edit** opens the Edit view: the image as it is, with a text field for each note.
- **🎨 Embed** opens the Embed view: every note drawn on the image the way Danbooru draws an embedded note. See [Embedded Notes](Embedded-Notes).
- **✓ Confirm** sends your local changes to the server. See [Confirm and Sending](Confirm-and-Sending). It glows orange while there is something to send.

While editing, the item of the view you are in turns editing **off**, and the other one **switches view**. Switching keeps your notes, their ↶ history and the draft.

## Idle, Edit and Embed

| State | What you see | What you can do |
|---|---|---|
| **Idle** | The 📝 button only. | Nothing else. The script leaves the page alone. |
| **Edit view** | The ✏️ button, and every existing note as a colored box. | Tap a box to edit its text. Tap empty image space to drop a new box. |
| **Embed view** | The 🎨 button, and every note drawn on the image as an embedded note. | Tap a note to style its box and text. Tap empty image space to drop a cover. |

Turning editing on loads the image's size and the post's existing notes from Danbooru. Existing notes become boxes you can move, edit or delete.

The two views are two ways of looking at the same notes. The rest of this manual says "Edit mode" for editing being on, in either view, unless a page says otherwise.

Turning editing off with unsent changes throws them away, so the script asks first.

## Moving the floating button

1. Press and hold the button for about 1 second. A short vibration (where the device supports it) and a `Drag to reposition` message confirm drag mode. The button turns orange and grows.
2. Drag it anywhere. It stays inside the screen with a margin.
3. Release. The position is saved in your browser and kept across pages and reloads.

A short tap never starts drag mode, so you won't trigger it by accident.

## Messages

Short messages appear at the bottom of the screen. While the note popover is there, typically with the keyboard up, they appear at the top instead, so they never cover Commit, Cancel or Delete.

- **They leave by themselves** after 4 to 8 seconds, depending on how long the text is.
- **Tap a message to close it sooner.** Nothing else reacts to that tap: the popover, the keyboard and the arc menu stay as they are.
- **The border shows the kind:** green for success, yellow for a warning, red for an error. Warnings and errors also start with `⚠️`.
- **The draft prompt is the exception.** It stays until you choose **Restore** or **Discard**. See [Drafts and Recovery](Drafts-and-Recovery).

What each message means is listed in [Troubleshooting and FAQ](Troubleshooting-and-FAQ).
