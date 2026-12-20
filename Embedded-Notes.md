Danbooru can draw a post's notes **on the image**: a box in the bubble's color over the original lettering, with the translation on top. These are *embedded notes*. Until now that meant typing HTML and CSS by hand. From v6.0 the script has a second view, **Embed**, where you do it with buttons and sliders and see the result on the image as you go.

<!-- SCREENSHOT: 03-embed-view.png — a post in the Embed view -->

Everything on this page happens in the Embed view. The Edit view works as described in [Working with Notes](Working-with-Notes); both show the same notes.

## Edit view and Embed view

Open the arc menu and tap **🎨 Embed**. The floating button shows 🎨 while you are in it.

| | Edit view (✏️) | Embed view (🎨) |
|---|---|---|
| **The image** | As it is, with every note as a colored box. | Every note drawn the way Danbooru draws an embedded note: box color, round corners, rotation, text. |
| **A tap on empty image** | Makes an empty text note. | Makes a [cover](#covers). |
| **The popover** | Text field and Preview. | Two tabs, **Box** and **Text**, with a row of controls each. |

- **Switching views keeps everything**: your notes, each note's ↶ history and the draft. Tap the other view's item in the arc menu. A note that is open is closed first, the same as tapping another box.
- **Tapping the item of the view you are in turns editing off.** So does a double-tap on the floating button, or `Shift + N`.
- **You can use the Embed view on any post**, with or without notes, whether or not the post has embedded notes turned on yet. See [Sending](#sending-the-embed-notes-switch).

### What the outlines mean

Each note keeps the Edit view's color as an outline around what is drawn:

| Outline | Meaning |
|---|---|
| **Blue, dashed** | On the server, no local changes. |
| **Green** | Has local changes that are not sent yet. |
| **Red** | Marked for deletion. |
| **Orange** | Selected. Its own rectangle is shown dashed as well; that is the part you drag and resize. |

Text you have just typed is drawn **dimmed** for a moment. The script asks Danbooru how it will render the note, and draws it at full strength once the answer is in. What you then see is what readers will see.

Moving, resizing, the corner zones, ↶, Commit, Cancel, Delete and History work as in the Edit view.

## Covers

A **cover** is a note with a box and no text: a white rectangle that hides the original lettering.

<!-- SCREENSHOT: 04-cover.png — a new cover over a bubble's text -->

- **Tap empty image space** to make one. Its popover opens on the **Box** tab.
- **Drag its corners** until it hides the lettering, then give it the bubble's [color](#color) and [corners](#corners).
- **To put the translation on it**, open **Text › Edit** and type. The text and its cover are one note.
- **A cover you never touched goes away** when you tap elsewhere. One you moved, resized or styled is kept, as if you had tapped Commit.
- **Cancel** and **Delete** remove a new cover either way.

A new cover drawn over a note that has text says `Covers a text note — put the text on top in Order`. See [Order](#order).

## The Embed popover

The popover is the Edit view's, a little taller, with two tabs. Its size is the same on every tab and row.

- **Every change shows on the image at once.**
- **Every change is one ↶ step.** A slider drag is one step however far it went.
- **Commit, Cancel, Delete and History** are the same buttons as in the Edit view.
- **A tap on the image** closes the popover and keeps your changes, as with Commit. **Cancel** or `Esc` throws them away.
- **The popover turns almost clear while the page scrolls** under a finger, the mouse wheel or the scroll bar outside it, so you can see what it covers. It comes back when the scrolling stops. See [Working with Notes](Working-with-Notes#the-note-popover).
- **The note's length** (`54 / 5000`) and **view help** are on the bottom line, next to the version.

Side buttons:

| Button | What it does |
|---|---|
| **Show original** (a picture with a box over it) | Hides the selected note's box and text so you can read what is under it. Tap again to bring them back. It turns itself off when you select another note. |
| **↶ Undo** | Steps back through this note's history. |
| **Touch zones** (Box tab) | Hold to show the corner zones. |
| **Aa** (Text tab) | Opens the [style panel](Working-with-Notes#style-markup-the-aa-panel) for the selected text. |

<!-- SCREENSHOT: 14-show-original.png — Show original on -->

## The Box tab

### Color

<!-- SCREENSHOT: 05b-color-eyedropper.png — the Color row after the eyedropper -->

- **Swatches:** white, black, the colors other notes on this post already use, and Danbooru's default (the dashed one, which takes your color out). They are one line, seven to its width. When the post uses more colors, half of the next swatch shows at the right edge: swipe the line for the rest, or with a mouse turn the wheel over it or press and drag it. A drag doesn't pick the color it started on.
- **HEX field:** six digits, such as `#fff6d8`.
- **Eyedropper:** tap it, then tap the spot whose color you want: anywhere on the image, such as a bit of the bubble between the letters, or the background next to the note. While it waits, the selected note is hidden so you can see the image under it (`Tap a spot to pick its color — note hidden`); it comes back after the tap. It reads a small circle around the spot, about 3 px on screen, from the image file and takes its middle value, so a thin line or JPEG noise doesn't tint it. One tap picks one color, as one ↶ step. Tap the eyedropper again or press `Esc` to stop without picking. You can scroll and zoom while it waits; zoom in to hit a small spot. The style panel's Text, Strk and BG pickers have the same eyedropper for the text's colors (v6.6); see [Picking a color from the image](Working-with-Notes#picking-a-color-from-the-image-v66).

There is no transparent choice: Danbooru draws a see-through color as its default color.

#### Page background (v6.5)

On a picture with a see-through background, the page itself shows behind it, in each viewer's theme: white on a light theme, dark grey on a dark one. A white cover there looks right on one theme and wrong on the others. So **tap the eyedropper on a see-through spot** and the box takes the page's own background instead: `Clear spot — page background, Edge & Gradient off`.

- The box is drawn in **each viewer's theme color**, so the cover matches the page on every theme.
- The note's text takes **the page's text color** too. Danbooru draws embedded text black on every theme, which can't be read on a dark page. Text you colored yourself with **Aa** keeps your color.
- The **HEX field reads `page`**, and the chip shows your theme's color.
- **Edge and Gradient are off** for such a box (Danbooru doesn't allow a theme color in either), and any edge or gradient it had is taken out.
- On a new cover with no text yet, what you type in **Text › Edit** gets the page's text color.
- **To leave it**, pick a swatch, type a color or pick the default. The page's text color goes with it. ↶ takes either step back whole.
- A spot counts as see-through when more than half of the small circle is. The faint fringe around a see-through picture's lines doesn't tint a color you pick.
- Presets, Recent and Copy carry the page background. **Apply to others** leaves it out, because it would also change their text.

In the note's text the box color is `var(--body-background-color)`, and the text sits inside `<div style="color: var(--text-color)">`.

#### Edge

Under the swatches, after the Gradient switch. Softens the box's edge: its color fades out past the outline, so a cover over the picture's own text doesn't end in a hard line.

- **0 to 3 pixels** of the original image, so it looks the same at any size the image is shown. The image shows it while you drag; the note changes when you let go, as one ↶ step.
- **Inside the box nothing changes**, so what a cover hides stays hidden. Only the outside of the edge fades.
- The edge **keeps the box's color and corners** when you change them later.
- **`no box color`**: the edge takes the box's color, so pick one first. The slider is off until then.
- **`page background`**: a box in the [page background](#page-background-v65) can't have an edge. Pick a color first.
- **`custom edge`**: an edge written by hand in the text. The row leaves it alone.

In the note's text the edge is a second, empty element right after the box settings.

#### Gradient

The square button at the start of the line under the swatches. It gives the box two colors that blend into each other.

<!-- SCREENSHOT: 05c-color-gradient.png — the Color row with a gradient and the direction pad open -->

- **Switch it on:** the box's color fades to a darker one (a lighter one for a dark color), top to bottom. White if the box had no color.
- **The two colors:** the two squares after the switch are the first and second color. Tap one, then a swatch, the HEX field or the eyedropper changes that one. The picked square has an orange outline.
- **Direction:** the next button shows the gradient with an arrow. Tap it for a small pad of nine: the eight around the edge send the second color toward that side or corner, the middle one spreads it from the middle out. A tap picks and closes the pad.
- **⇄** swaps the two colors.
- Each change is **one ↶ step**, and the image shows it at once.
- The **first color is the box's own color**, so the note keeps that color where a gradient isn't shown. Presets save and copy the gradient with the rest of the look, and the Rotate flips turn its direction too.
- **No Edge with a gradient.** Switching it on takes a soft edge out, and the Edge slider comes back when you switch the gradient off.
- **No default color with a gradient.** The dashed swatch is off; switch the gradient off first.
- **No gradient on the [page background](#page-background-v65).** The switch is off; pick a color first.
- **`custom gradient`**: a gradient written by hand in another form (an angle, more colors). The switch is off for that note and leaves it alone.
- With the mouse over an embedded note, Danbooru draws a thin border around it. On a box with a gradient that border is hidden under the gradient; the shadow still shows.

In the note's text the gradient is also an empty element right after the box settings, in place of the edge.

### Corners

<!-- SCREENSHOT: 06-corners.png — an oval made with the two sliders -->

1. **Pick what to round** on the small drawing. A corner picks that corner alone, a side picks its two corners, and the circle in the middle picks all four. Tapping the corner or side that is already picked picks all four again.
2. **Drag the slider.** It changes only the corners that are lit; the others keep their own rounding.

The two sliders are linked at first and give a round corner. Tap the **link** button between them to move them separately, for an oval corner. Unlinked, both at the far end make the box an ellipse.

### Rotate

<!-- SCREENSHOT: 09-rotate.png — a caption turned to match the drawing -->

- **Slider:** −180° to 180°. It catches at every 45°.
- **`−1°` / `+1°` and the angle field:** for an exact angle. Press Enter or leave the field to apply it.
- **Three flips:** mirror the box's shape left to right, top to bottom, or both. The corners swap sides and the angle turns the other way. The text is **not** mirrored; for that see [Mirror](#mirror) in the Font row.
- **0°** takes the rotation out.

**A turned note has to stay inside the image.** Danbooru moves a turned note back in, and marks it out of bounds, when its corners reach past the image's edge. So:

- When an angle makes a corner stick out, the note **moves in** by as much as needed. Turn it back and it returns to where it was.
- An angle that fits nowhere is refused: `⚠️ Box too large to turn that far — make it smaller first`.
- A turned note **can't be dragged or resized** past that limit, in either view. It stops a few pixels short of the right and bottom edges.

### Order

When notes overlap, this row decides which is on top.

<!-- SCREENSHOT: 10a-order-before.png and 10b-order-after.png — a text note moved above its cover -->

- It lists the selected note and the notes that overlap it, **top first**.
- **▲ ▼** move a note up or down, one place at a time.
- **Drag a row** to move a note several places at once. On a phone, hold the row until it lifts, then move it; a swipe that starts at once still scrolls the list. With a mouse, just drag it. The list scrolls by itself when you reach its top or bottom, and the whole move is one ↶ step.
- **⚠** marks notes whose order isn't fixed: Danbooru stacks them by where they happen to come in the page. Moving one fixes it.
- The row is dimmed when nothing overlaps the selected note.

Danbooru has six levels for this. A move may also change the level of the notes around it; they turn green and are sent with your next ✓ Confirm. If a pile can't be arranged in six levels: `⚠️ Too many layers here — Danbooru has only 6 levels`.

### Presets

A *look* is a box's color (with its gradient) and corners, the text's place in the box, and the note's alignment and font size. It never includes rotation or order.

<!-- SCREENSHOT: 11-presets.png — Recent, the three built-in looks and a saved one -->

| Control | What it does |
|---|---|
| **Recent** | The look of the last box you edited. |
| **Bubble / Round / Square** | Three built-in white boxes. |
| **Look 1, 2, …** | Looks you saved, up to ten. **Hold one** to delete it. |
| **Save** | Saves the selected note's look. |
| **Clear** | Takes the box settings out of the note. The text stays. |
| **Copy** | Then tap another note: its look is copied to this one. |
| **Apply to others** | Gives this box to **every note on the post that has no box yet**. It asks first, with the number of notes. Their text is not touched, and one ↶ takes it all back. |

Saved looks are kept in your browser, for all posts. With more than four slots the line scrolls sideways: swipe it, or with a mouse turn the wheel over it or press and drag it. A drag doesn't apply the look it started on, and doesn't ask to delete it.

## The Text tab

### Edit

The note's text, as in the Edit view, markup included. Select text and tap **Aa** for bold, color, stroke and the rest. The style panel has no Size or Font list here; the [Size & align](#size--align) and [Font](#font) rows do that.

The first lines of a styled note are often tags. The field scrolls so the line your text starts on is at the top, and **the tags are dimmed**, so the words of the note stand out. The text itself, the cursor and the selection look as usual.

**With a mouse**, the cursor is already in the note when this row comes up, before its first word, ready to type. Coming back to the row while typing keeps the cursor where you left it. On a phone nothing is focused until you tap the field, so the keyboard doesn't come up when you only want to read.

### Size & align

<!-- SCREENSHOT: 07-text.png and 08-size-align.png — typed text, then sized to fit the bubble -->

| Control | What it does |
|---|---|
| **Font size** (− / field / + and slider) | With text selected, sizes the selection. With nothing selected, sizes the whole note. The slider catches at 100, 150 and 200%. On a note without text it says `no text` and is off. |
| **Left / center / right** | Aligns the lines. |
| **No wrap** (↔) | Keeps the text on one line. |
| **Position** (3 × 3 pad) | Where the text sits in the box: a corner, a side or the middle. |

Sizes are percentages because Danbooru scales note text with the image: a note looks the same on a phone and on a desktop.

### Font

<!-- SCREENSHOT: 12-font.png — the Font row with a font lit -->

A strip of the fonts Danbooru serves: **Default** and its twelve note fonts, each button written in its own font.

- **With text selected**, a tap sets the font of the selection. **With nothing selected**, it sets the whole note's font. The row title says which (`selection` or `whole note`).
- **The font the text has now is lit.** A font Danbooru draws under another name counts as that font, so a note written with `Comic Sans MS` lights **comic**.
- **Default** takes the font out.
- **Swipe the strip sideways** to see the rest. It scrolls on its own; the page stays where it is. With a mouse, turn the wheel over it, or press and drag it: a drag doesn't pick the font it started on.
- Each tap is one ↶ step, and the new font shows as soon as Danbooru has drawn it.
- A font that isn't one of Danbooru's (typed by hand) lights nothing. The row says `custom font — edit in the text` and leaves it alone.

Only Danbooru's own fonts are offered: a note can't load a font from anywhere else.

#### Mirror

<!-- SCREENSHOT: 12-mirror.png -->

Under the fonts. Turns the letters over: **Left–right**, **Up–down** or **Both** (the three icon buttons; their tooltips say which is which). For text seen in a mirror or through glass. Tap the lit button again to take the mirror out. To flip the box instead, use the flips in [Rotate](#rotate).

#### Soften

Beside the Mirror buttons. Blurs the letters a little, so the translation doesn't look pasted onto a picture whose own lettering is soft. It shows most on a small image displayed large.

- **0 to 2 pixels** of the original image, in quarter steps. The image shows it while you drag; the note changes when you let go, as one ↶ step.
- It blurs **the text, its stroke and its shadow**, not the box's color.
- It stays the same on the image when you change the font size.
- **`custom filter`**: the note is blurred some other way in its text. The slider is off and that blur is kept.

### Shadow

<!-- SCREENSHOT: 13-shadow.png -->

One shadow for the whole note. On a note without text the row says `no text` and is off.

- **Direction pad:** tap where the shadow falls. The middle is a **glow** all around. Tap the lit cell to remove the shadow.
- **Distance** and **Blur** sliders.
- **Color:** black, white or HEX.

A shadow and a stroke (style panel › Strk) can be used together. When the stroke is thick enough to cover the shadow on your screen, the row says `Hidden by the stroke`; raise Distance.

## Sending: the Embed notes switch

Box settings are only drawn on a post that has **embedded notes** turned on. On other posts Danbooru shows the notes the usual way and ignores the box.

<!-- SCREENSHOT: 15b-confirm.png — the Confirm popover with the switch -->

✓ Confirm works as described in [Confirm and Sending](Confirm-and-Sending), with two additions.

**The `Embed notes` switch** sets that post setting.

- It is **already on** when what you are sending gives a note a box, or when the post has embedded notes.
- You can switch it either way. Nothing turns it off for you.
- Turning it on says how many notes will be drawn on the image, for example `All 12 notes on this post will be drawn on the image`. That is every note on the post, not only yours.
- A changed value is listed in the summary as `Embed notes: Off → On`, and counts as one pending change on the floating button until it is sent.
- In the Embed view, ✓ Confirm opens even with no note changes, so you can change the switch alone.

**`Box added: N notes`** in the summary counts notes that got a box and nothing else, such as the ones **Apply to others** changed. They are listed apart from `Edited` because their text is exactly as it was.

## What Danbooru draws, and what it doesn't

The Embed view shows what Danbooru will draw, so you rarely need to know the rules. For the cases where something you typed by hand doesn't show:

- **Only the first box settings element in a note counts.** A second one does nothing, and the script never writes one.
- **Danbooru takes five things from it:** background color, corner radius, the first `rotate()`, and where the text sits across and down. Plus the order level.
- **A see-through background color is drawn as the default color.**
- **A rotation the script can't read** (written with `calc()`, for example) is left exactly as written. The Rotate row says `Custom rotation — edit it in th