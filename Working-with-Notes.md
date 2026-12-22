Everything on this page happens in the Edit view (✏️). See [The Interface](The-Interface) for how to turn it on. Drawing notes on the image, with box colors, round corners and rotation, is the Embed view's job: see [Embedded Notes](Embedded-Notes).

## Creating a note

| Input | Result |
|---|---|
| **Tap on the image** away from other boxes (touch or mouse) | Drops a default-sized box at the tap point, kept inside the image. Its popover opens with the text field focused. |
| **Tap close to a box** (touch) | Selects that box instead. See [Taps near a box](#taps-near-a-box). |
| **Click and drag on the image** (mouse only) | Draws a box of any size. A dashed yellow outline previews it while you drag. |
| **Tap an existing box** | Selects it and opens its popover. |

The default box is 10% of the image's shorter side, between 48 and 150 px **on screen**, whatever the zoom level. Zoomed in, it covers less of the image, so to mark something small, such as a single glyph, pinch-zoom in first. 48 px is also the smallest size a resize allows, so a new box never jumps in size the first time you touch a resize handle.

Right after you turn on Edit or Embed, the post's existing notes take a moment to load. Until their boxes appear, a tap on the image makes no box and only shows `Loading notes — tap again in a moment`, so a new box doesn't land on top of a note that is about to show up. If the notes can't be loaded, you can still make boxes.

While a popover is open, tapping empty image space closes it instead of creating another box, and **keeps what you did**, as if you had tapped Commit: the text, moves and resizes. A new box left empty is removed. To throw changes away, use **Cancel** or `Esc` instead. Tap again to create the next one.

### Taps near a box

Small boxes are hard to hit with a finger: a vertical speech bubble can be only about 10 px wide on a phone. So a touch tap that lands **within 24 px of a box** (on screen) doesn't create a new box:

- **One box is clearly the nearest:** it is selected and its popover opens. A **dashed outline with a +** marks where a new box would have gone. If you did mean a new box, tap the **+** and it is created there. The outline goes away as soon as you Commit, Cancel or select something else.
- **Two or more boxes are about equally close** (their distances from the tap differ by 8 px or less): nothing is selected. A list of the nearby notes opens, nearest first, each with its text, and the dashed outline shows where a new box would go.
  - Tap a row once: its box is outlined in yellow, so you can see which note it is.
  - Tap the same row again: that note opens for editing.
  - **+ New note here** (or the **+** on the outline) creates the new box.
  - A tap outside the list, or Esc, closes it without doing anything.

The 24 px and 8 px are measured on screen, so the further you zoom in, the less often a tap counts as near a box or ambiguous. On a post packed with tiny notes, zoom in until the box you want is clearly apart from its neighbors.

The dashed outline never blocks other boxes: if it covers a neighbor, tapping the neighbor still selects it. Only the **+** in its middle creates.

With a mouse, a click on empty image space always creates a box as before.

## The note popover

<img width="648" height="757" alt="1000024994" src="https://github.com/user-attachments/assets/0cb59609-36d2-4274-806d-73a2863608f0" />

| Control | What it does |
|---|---|
| **Text field** | Type or edit the note. Tags are dimmed so the words of the note stand out, and a note opens scrolled to the line its text starts on. With a mouse the cursor is already before its first word; on a phone nothing is focused until you tap the field, so the keyboard stays down. |
| **👁 Preview** (header) | Shows the note the way Danbooru will render it, markup included. The text goes through Danbooru's own sanitizer, so this is what readers will see. Tap **✎ Edit** to go back. Links in the preview can't be tapped. |
| **Length** (header, e.g. `54 / 5000`) | The note's length as Danbooru counts it. See [The 5000-character limit](#the-5000-character-limit). |
| **view help** (header) | Opens Danbooru's help page on notes in a new tab. |
| **Touch zones** (side, dashed box with an eye) | Hold to show the box's invisible corner zones. Useful on small boxes. |
| **↶ Undo** (side) | Steps back through this note's history: commits, moves, resizes, a delete, and style changes one at a time. Every box has its own history. |
| **Aa** (side) | Opens the [style panel](#style-markup-the-aa-panel). Dimmed with nothing selected and for a selection that can't be styled; tapping it then tells you what to select. See [What you can select](#what-you-can-select). |
| **Commit** | Saves the text and position as this note's local checkpoint and closes the popover. The box stays green. **Nothing is sent** until ✓ Confirm. |
| **Cancel** | Discards uncommitted changes. A brand-new box that was never committed is removed. A committed or existing note goes back to its last checkpoint. |
| **Delete** | A brand-new box is removed at once. A committed or existing note turns red and dashed. It is only deleted on the server at ✓ Confirm, so ↶ can bring it back until then. |
| **History** | Opens the note's version history on Danbooru in a new tab. Disabled for notes that aren't on the server yet. |

The translation tags are not in this popover. You set them once per ✓ Confirm. See [Confirm and Sending](Confirm-and-Sending).

**While you scroll the page** with a finger outside the popover, the mouse wheel or the scroll bar, the popover and the style panel turn almost clear, so you can see what they cover. They come back as soon as the scrolling stops. A drag that starts on the popover itself, or the page moving because a field got the focus or the keyboard came up, leaves them as they are.

### Switching to another box

You don't have to tap Commit before moving on. Tapping another box closes the current popover:

- A **new box with text** is committed for you, exactly as if you had tapped Commit. ↶ can still undo it.
- A **new box left empty** is removed.
- **Edits to an existing note** stay on the box (green) and wait for ✓ Confirm.

Tapping empty image space closes the popover the same way, except that an existing note's edits become its checkpoint, as with Commit, so a later Cancel no longer undoes them. ↶ still does.

The exception is a note over the length limit, described next.

## The 5000-character limit

Danbooru refuses any note longer than 5000 characters. It does not shorten it; the whole note is rejected.

- **Markup counts.** The limit applies to the text as stored, so `<b>`, `<span style="…">` and other tags are included.
- **The counter matches the server.** A line break counts as 2 and an emoji as 1, the way Danbooru counts them.

While a note is over the limit:

- The counter turns **red**.
- **Commit is disabled**, and so is `Ctrl/Cmd + Enter`.
- **You can't switch to another box.** A message asks you to shorten the note first.

To continue, do one of these:

- **Shorten the text** and tap Commit. Typing is never blocked, so you can paste a long text and trim it.
- **Cancel.** A new box is removed. An existing note goes back to its last committed text.
- **Delete** the note.

## Style markup (the Aa panel)

<img width="456" height="601" alt="The style panel" src="https://github.com/user-attachments/assets/bdfe998c-a04d-421f-b86f-1af4ef7cb062" />

Select text in the text field, then tap **Aa**. Each button changes only the selected text and keeps it selected, so you can stack styles by tapping in sequence. A style that is already applied lights up its button; tapping it again removes that one style and leaves the others.

Choosing again changes the style instead of adding another layer:

- **A new font, size or color replaces the one the text has**, also on parts inside the selection that had their own, so the new value shows on all of it. **Default** takes it out of all of them.
- **A selection that takes in a tag** (`<b>Hello</b>` selected with its tags) counts as styled with it: **B** lights up, and tapping it takes the `<b>` off.
- **Applying a tag over a wider selection** takes the same tag out from inside first, so there is no `<sub>` inside `<sub>` (drawn smaller twice) and no link inside a link.

| Group | Buttons | Result |
|---|---|---|
| **Weight and decoration** | B / I / U / S | `<b>` / `<i>` / `<u>` / `<s>` |
| **Position** | sub / sup | `<sub>` / `<sup>` |
| **Semantic** | tn / code | `<tn>` (translator's note) / `<code>` |
| **Link** | a | Asks for a URL. A pasted Danbooru URL becomes a relative link. |
| **Ruby** | ruby | Asks for a reading and wraps the text as `<ruby>base<rt>reading</rt></ruby>`. |
| **Color** | Text / Strk / BG | 14 swatches, an eyedropper and a HEX field. Stroke has an Advanced section for thickness (1 to 3 px) and sides. See [Changing a stroke](#changing-a-stroke) and [Picking a color from the image](#picking-a-color-from-the-image-v66). |
| **Size** | dropdown | −2 / −1 / Default / +1 / +2 / +3 (70% / 85% / normal / 125% / 150% / 200%). Not shown in the Embed view, which has the [Size & align](Embedded-Notes#size--align) row. |
| **Font** | list | Danbooru's 12 note fonts, each shown in its own typeface, on a phone as well. Not shown in the Embed view, which has the [Font](Embedded-Notes#font) row. |

The transparent swatch (Strk and BG), left of the HEX field, clears that property. For Text, black does the same, because black is already the default.

Each style change is one step for ↶. Plain typing uses the browser's own undo, so ↶ isn't filled with single keystrokes.

On a desktop, B, I, U, S, sub and sup have keys that work in the text field without opening the panel: `Ctrl/Cmd + B`, `I`, `U`, `Ctrl/Cmd + Shift + X`, `Ctrl/Cmd + ,` and `Ctrl/Cmd + .`. See [Keyboard shortcuts](Desktop-and-Mobile-Tips#keyboard-shortcuts).

The style panel opens where there is room: to the right of the note popover, else to its left, else below it. It keeps its side while you pan or zoom.

### Picking a color from the image (v6.6)

The Text, Strk and BG pickers have an eyedropper button left of the HEX field.

1. Tap the eyedropper. It turns orange and a message says `Tap a spot to pick its color`. In the Embed view the note is hidden meanwhile so you can see the image under it (`… — note hidden`); it comes back after the tap.
2. Tap the spot whose color you want, for example the color of the original lettering. The color goes into the HEX field and the picker stays open.
3. Check it, change it if you like, and tap ✔. For **Strk**, closing the picker also applies it.

The eyedropper reads the image file, not the screen, so it works at any zoom. A see-through spot has no color: `Clear spot — no color there, try another`. Tap the eyedropper again, press `Esc` or close the picker to stop without picking. If the image can't be read, the button is dimmed; use a swatch or type the color.

This is the same eyedropper as **Box › Color** in the Embed view, but there one tap writes the box color at once; here the color waits in the HEX field until you apply it.

### Changing a stroke

The Stroke picker opens on the stroke the selected text already has: its color is in the HEX field, and its thickness and sides are under Advanced.

- **Choose only a new color** and the stroke keeps its thickness and sides.
- **`Custom stroke`** means the stroke was written by hand in a shape the picker can't draw. A new color still keeps it; choosing a thickness replaces it.
- **The transparent swatch removes the stroke** and leaves a shadow from the Embed view's [Shadow](Embedded-Notes#shadow) row in place.

### What you can select

A note is stored as HTML, so the text field shows tags such as `<b>` and `<span style="…">` next to the text itself. A style button wraps the selection in a new tag, and that only works if the selection is text:

- **Text between the tags** can be styled.
- **Text together with whole tag pairs** can be styled too, for example a line that already contains `<b>bold</b>`.
- **Tags hanging off the ends are left out for you.** If a selection runs a little past the text into tags, such as `>This is it</b>` or the middle of `<span style="…">` up to the text after it, the style goes on the text alone. This is the usual case when selection handles land one character off on a phone.
- **A tag cut between two pieces of text** can't be left out, so such a selection can't be styled: for example `bold</b> and more`, which takes only half of a pair with text on both sides. Neither can a selection that covers nothing but tags.

For a selection that can't be styled, **Aa is dimmed** and the style panel closes if it was open. Pressing it shows `Select only the note text, not part of a tag`. Danbooru's own editor doesn't check this; wrapping such a selection would leave broken markup in the note.

With nothing selected Aa is dimmed as well, and a tap shows `Select the text to style first`.

**Hold the dimmed Aa to see where the text is.** While you press it, the parts of the text field that are note text are tinted and the tags are left plain. The tint fades out when you let go. A short tap shows it for a moment.

Tags are read the way Danbooru reads them:

- A `>` inside a quoted attribute value, as in `href="/posts?tags=score:>10"`, does not end the tag.
- Elements that need no closing tag (`<li>`, `<p>`, `<rt>`) count as whole.
- A tag that is never finished, such as a `<b` at the end, takes everything after it with it: none of that is text until the tag is closed.

## Moving and resizing

Each selected box has four invisible corner zones with generous touch padding:

<img width="598" height="473" alt="Corner touch zones" src="https://github.com/user-attachments/assets/d737e8ff-fb29-4e2c-8d1d-afcaf4a61bbc" />

- **↖ and ↘** (top-left, bottom-right) resize the box.
- **✥** (top-right, bottom-left) move it.
- **The box itself** can also be dragged to move it.

Each corner zone is 32 × 32 px on screen at any zoom. On a very small box (under about 16 px on screen) the top and bottom zones overlap; where they do, the bottom zone wins. Hold the touch-zone button in the popover to see the zones.

The box always stays inside the image. A resize handle stops at the image edge: pulling it further does nothing, and the rest of the box stays where it is.

**With a mouse, keys change a drag.** Hold **Shift** while resizing to keep the box's shape, or **Alt** (**Option** on a Mac) to resize it around its center; hold both for both. Hold **Shift** while moving to keep the box on a straight line across or down. See [Resizing and moving with keys](Desktop-and-Mobile-Tips#resizing-and-moving-with-keys).

A note with a **rotation** in its box settings stops a little earlier: Danbooru pushes a turned note back when its corners reach past the image, so the script doesn't let you put one there. See [Rotate](Embedded-Notes#rotate).

**On a touch screen or with a pen, tap a box to select it, then drag.** A swipe that starts on a box you haven't selected scrolls the page and leaves the box where it is. This keeps a scroll through a post full of notes from moving someone's note by accident. With a mouse, press-and-drag works on any box in one motion.

Each move or resize is one step for ↶, so a slip can be undone without losing the text. If the browser or system interrupts a drag (a notification, a back gesture), the box returns to where the drag started.

When boxes overlap, the smaller one is on top, and the selected one is above all others.

### The smallest size

A resize can't make a box smaller than **48 px on screen**. This keeps the four corner zones from piling up on top of each other. The limit is measured on screen, so at 4× zoom a box can be resized down to a quarter of that part of the image.

A box can still be smaller than 48 px when you look at it: one you shrank while zoomed in and then zoomed out of, or a small note someone else made. Selecting and moving such a box works normally, but **touching a resize handle while zoomed out makes it jump to 48 px**. To fine-tune a small box, zoom in until it is at least 48 px on screen first. If it did jump, ↶ puts it back.

The image edge comes first. A small box next to an edge grows only as far as the edge, even if that leaves it under 48 px, and one that already touches the edge on that side keeps its size.

## Box colors

<img width="646" height="562" alt="1000025005" src="https://github.com/user-attachments/assets/eeba2409-6631-4f56-a5a4-70760d5221c0" />

| Color | Meaning |
|---|---|
| **Blue** | On the server, no local changes. |
| **Green** | Has local changes (text or position) that are not sent yet. |
| **Red, dashed** | Marked for deletion. ↶ restores it until ✓ Confirm. |
| **Orange** | Selected. Its popover is open. |

If more than one applies, the order is selected, then deleted, then changed. One exception: a deleted box you select stays red and dashed, so you can see what ↶ would restore.