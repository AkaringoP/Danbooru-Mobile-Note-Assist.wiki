## On a desktop

### Keyboard shortcuts

| Shortcut | When | Action |
|---|---|---|
| `Shift + N` | No popover open, no text field focused | Turn editing on (in the Edit view) or off (from either view). A message confirms the new state. |
| `Shift + Enter` | Edit mode on, no popover open, no text field focused | Run ✓ Confirm without opening the arc menu. |
| `Ctrl/Cmd + Enter` | In the note's text field | Commit the note, the same as tapping **Commit**. |
| `Ctrl/Cmd + Enter` | Confirm popover or error window open | The main action: **Submit** or **Retry**. |
| `Esc` | Note popover open | Close it, the same as **Cancel**: a brand-new box is removed, other notes go back to their last checkpoint. A click on the image closes it too, but keeps your changes like **Commit**. |
| `Esc` | Eyedropper waiting for a click | Stop waiting without picking a color. The popover stays open. |
| `Esc` | Confirm popover or error window open | **Cancel**. |

In the text field, `Enter` and `Shift + Enter` add a line break as usual. `Shift + N` and `Shift + Enter` do nothing while the Confirm popover or the error window is open, so a submission in progress isn't disturbed.

While you are composing text with an input method (Korean, Japanese, Chinese), `Esc` and `Ctrl/Cmd + Enter` are left to the input method and don't close or commit the note.

### Drag-to-create

With a mouse you can **click and drag** on the image to draw a box of any size. A dashed yellow outline previews it. A press that moves less than 5 px counts as a click and drops a default-sized box.

Touch always uses tap-to-create, because dragging on the image is already used for scrolling and pinch zoom.

### Mouse differences

With a mouse, pressing on any box selects and drags it in one motion. On touch and pen you select first, then drag. See [Moving and resizing](Working-with-Notes#moving-and-resizing).

In the Embed view, when **Text › Text** comes up (a note opened on it, or the row picked), the cursor is already in the note before its first word, so you can type at once. On a touch screen the field is left unfocused instead, so the keyboard stays down.

## On a phone

- **Pinch-zoom freely.** The popover, arc menu, floating button and messages keep the same size on screen at any zoom level. Zoom in on a bubble before tapping and the box lands precisely.
- **Zoom in for small boxes.** A new box and the smallest resize (48 px) are measured on screen, so zooming in lets a box cover a smaller part of the image.
- **Resize small boxes while zoomed in.** Touching the resize handle of a box that looks smaller than 48 px makes it jump to 48 px. Zoom in first; if it jumped, ↶ undoes it. See [The smallest size](Working-with-Notes#the-smallest-size).
- **A slightly missed tap selects the box.** Tapping within 24 px of a box selects it; the dashed **+** next to it is there if you meant a new box. If two boxes are about equally close, a list asks which one. See [Taps near a box](Working-with-Notes#taps-near-a-box).
- **Hold the touch-zone button** (dashed box with an eye) when a box is small. The corner zones reach about 30 px past the visible edge and are invisible until you hold it.
- **Select, then drag.** A swipe over notes you haven't selected scrolls the page.
- **Tap another box to move on.** You don't need Commit between boxes. See [Switching to another box](Working-with-Notes#switching-to-another-box).
- **Tap the image to close a note.** Your changes are kept, as with Commit. Use **Cancel** to throw them away.
- **Check with Preview.** 👁 Preview shows the note as Danbooru will render it before you send anything.
- **Don't fuss over selection handles.** A selection that runs a character into a tag at either end is styled without the tag parts.
- **Hold a dimmed Aa.** If Aa is dimmed while text is selected, the selection cuts through a tag between two pieces of text. Holding it tints the note's text so you can see where to select. See [What you can select](Working-with-Notes#what-you-can-select).
- **Tap a message to close it.** Messages move to the top of the screen while the note popover is at the bottom, and a tap dismisses one early. See [Messages](The-Interface#messages).
- **The style panel opens below** the note popover when there is no room beside it, so both stay visible.
- **Color, link and ruby pickers stay open while you scroll.** Only a plain tap outside closes them.
- **Your work survives the tab being closed in the background.** See [Drafts and Recovery](Drafts-and-Recovery).

### In the Embed view

- **A drag that starts on a row of controls never scrolls the page.** A slider's thumb missed by a few pixels used to move the page and the popover with it. Scroll from the tab names, the side buttons or the Commit row, or outside the popover. Two fingers still zoom.
- **Sliders catch at round values**: every 45° in Rotate, and 100 / 150 / 200% in Size. Use the − / + buttons or the field for the values in between.
- **Hold a saved look to delete it.** On a desktop, right-click it.
- **Tap Show original** to read the lettering under a cover without moving it.
- **The eyedropper picks the spot you tap**, from the image file, not the screen, so it works the same at any zoom and under a cover that already hides the bubble. Zoom in to hit a small spot between the letters. If the popover covers the spot, scroll the page while the eyedropper waits.
- **The text field dims the tags**, so the words of the note stand out. The keyboard only comes up when you tap the field.

## Next to Danbooru's own note tool

The script and Danbooru's built-in note editor never run at the same time:

- While Danbooru's `Translate` mode or a note edit dialog is open, the floating button is hidden and `Shift + N` shows a message asking you to close the native tool first.
- While this script's Edit mode is on, Danbooru's `N` shortcut and its `Translate` link are switched off.

Close one to use the other.