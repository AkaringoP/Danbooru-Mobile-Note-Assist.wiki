## Messages and what they mean

Messages appear at the bottom of the screen, or at the top while the note popover is in the way. They leave after 4 to 8 seconds, and a tap closes one sooner. See [Messages](The-Interface#messages). Versions before 5.3.0 word some of them differently, for example `Failed to load …`.

### While editing

| Message | Meaning | What to do |
|---|---|---|
| `⚠️ Over 5000 characters — shorten and Commit, or Cancel / Delete` | You tried to switch boxes while the current note is over Danbooru's limit. | Shorten it and Commit, or Cancel, or Delete. See [The 5000-character limit](Working-with-Notes#the-5000-character-limit). |
| `⚠️ Preview failed — …` | Danbooru refused to preview the note. The text after the dash is its reason. | Fix what the reason names. If there is no reason, check your connection and that you are logged in. |
| `Select the text to style first` | You tapped **Aa** with nothing selected. | Select text in the text field, then tap Aa. |
| `Select only the note text, not part of a tag` | You pressed **Aa** with a selection that cuts through a tag between two pieces of text, takes half of a tag pair with text on both sides, or covers only tags. (Tags hanging off the ends are left out for you.) | Hold Aa to see which parts are note text and select only those. See [What you can select](Working-with-Notes#what-you-can-select). |
| `Nothing to undo for this note` | ↶ has no earlier step for this box. | Nothing. |
| `Tap a spot to pick its color` | You pressed the eyedropper in the Text, Strk or BG picker (v6.6). | Tap the spot whose color you want; it goes into the HEX field. A second press, `Esc` or closing the picker stops without picking. |
| `Clear spot — no color there, try another` | The spot you picked for the Text, Strk or BG picker is see-through. Nothing changed. | Tap the eyedropper and pick a spot with color. |
| `Loading notes — tap again in a moment` | You tapped the image right after turning on Edit or Embed, before the post's notes were in. No box was made. | Wait until the note boxes appear, then tap again. |
| `⚠️ Image info unavailable — refresh the page` | The image's size could not be loaded, so a box can't be placed. | Reload the page and enter Edit mode again. |
| `⚠️ Image not on screen` | The image isn't visible where you tapped. | Scroll the image into view and tap again. |
| `⚠️ Couldn't load image info — try again` / `⚠️ Couldn't load notes — try again` | Entering Edit mode could not reach Danbooru. | Check your connection, then turn Edit mode off and on again. |
| `Danbooru's native note UI is active — close it first` | Danbooru's own note tool is open. | Close it, then turn Edit mode on. |
| `Discard all changes and turn off?` | You are leaving Edit mode with unsent changes. | **OK** discards them. **Cancel** keeps you in Edit mode so you can Confirm. |
| `Saved draft found (N notes). Restore your work?` | Unsent work from an earlier visit to this post was kept. | See [Drafts and Recovery](Drafts-and-Recovery). |

### In the Embed view

| Message | Meaning | What to do |
|---|---|---|
| `Embed mode on` / `Edit mode on` | You switched view from the arc menu. | Nothing. Your notes and their history are the same in both. |
| `Tap a spot to pick its color — note hidden` | You pressed an eyedropper in the Embed view (Box › Color, or the Text, Strk or BG picker). The selected note is hidden while it waits. | Tap the spot whose color you want. A second press or `Esc` stops without picking. |
| `⚠️ Couldn't read the image — use HEX or a swatch` | The image file could not be loaded for the eyedropper. The eyedropper stays off on this page. | Pick a swatch or type the color. |
| `Clear spot — page background, Edge & Gradient off` | You picked a see-through spot. The box now takes the page's own background, in each viewer's theme, and its text the page's text color. See [Page background](Embedded-Notes#page-background-v65). | Nothing. To use a color instead, pick a swatch or type one. |
| `⚠️ Clear spot — take the custom gradient out first` | You picked a see-through spot, but the box has a gradient written by hand that the script can't take out. | Remove the gradient in **Text › Edit**, then pick the spot again. |
| `⚠️ Box too large to turn that far — make it smaller first` | At that angle the note's corners would reach past the image wherever it is put. Danbooru would push it back. | Make the box smaller or choose a smaller angle. |
| `⚠️ Angle must be from −360 to 360` | The angle field got a number outside that range. | Type one inside it. |
| `Nothing to flip — it looks the same flipped` | The box has the same shape when mirrored that way. | Nothing. To mirror the letters, use Mirror in **Text › Font**. |
| `⚠️ Can’t flip this box — its corners or angle are custom` | The corners or the rotation were written by hand in a form the script can't read. | Edit them in the text, or set them again with the Corners and Rotate rows. |
| `⚠️ Too many layers here — Danbooru has only 6 levels` | The overlapping notes can't be put in that order with Danbooru's six levels. | Move a different note, or reduce the overlap. |
| `Covers a text note — put the text on top in Order` | The new cover lies over a note with text and would hide it. | Select the text note and move it up in **Box › Order**. |
| `Tap the note to copy its look from` | You tapped **Copy**. | Tap the note whose look you want. Any other action ends Copy. |
| `That note looks the same — nothing to copy` | The note you tapped already has this look. | Nothing. |
| `✓ Saved as Look N — hold it to delete` | The look was added to the Presets row. | Nothing. |
| `⚠️ 10 looks saved — hold one to delete it` | The Presets row is full. | Hold a saved look and delete it, then Save. |
| `Add this box to N notes without one?` | **Apply to others** is about to change that many notes. | **Apply** or **Cancel**. One ↶ takes it back, and the Confirm summary lists them as `Box added`. |
| `⚠️ Stroke hides the shadow — raise Distance` | The shadow you set is covered by the text's stroke on this screen. | Raise Distance, or make the stroke thinner. |
| `⚠️ Stroke would hide it — move it or recolor it` | That shadow would look like part of the stroke. It was not set. | Choose another direction, a longer distance or another color. |
| `⚠️ The note would pass 5000 characters — not changed` | The change would make the note longer than Danbooru allows. | Shorten the text first. |
| `⚠️ Too many previews — paused for a minute` | Danbooru asked the script to slow down its preview requests. New text is drawn dimmed until it resumes. | Keep working. Nothing is lost, and sending is not affected. |
| `Custom corners — edit them in the text` and similar, inside a row | That value was written by hand in a form the row can't show, so the row is switched off for this note and leaves the value alone. | Edit it in **Text › Edit**, or leave it. |

### While sending

| Message | Meaning | What to do |
|---|---|---|
| `No changes to send` | Nothing is pending. A new box counts only after **Commit**. | Commit at least one box, or change an existing note. |
| `Nothing to send — switch Embed notes first` | You tapped the dimmed **Submit** in a Confirm popover with no note changes (v6.6). It opened only for the Embed notes switch. | Change the switch to send it, or **Cancel**. |
| `Embed notes flag` in the error window | The notes were saved but the post's embedded-notes setting was not. | **Retry**. |
| `⚠️ Couldn't load tags — try again` | The post's current tags could not be read, so the Confirm popover did not open. Nothing was sent. | Check your connection and Confirm again. |
| `HTTP 422 — …` | Danbooru rejected that change. The text is its reason, e.g. `Note must be inside the image` or `Body is too long (maximum is 5000 characters)`. | Fix that note and Confirm again. The other changes in the batch were handled separately. |
| `HTTP 403 — Access denied` | Danbooru did not allow the change. Usually you are not logged in, or your account can't edit notes on this post. | Log in to Danbooru, reload, and try again. |
| `Skipped — rate limited` | Danbooru asked the script to slow down, so the rest of the batch was not sent. | Wait about a minute, then **Retry**. |
| `Request timed out after 20 s` | No answer came back in time. | **Retry**. A new note is checked against the server first, so it isn't created twice. |
| `not re-sent — the server could not be checked` | A new note may already be saved, and the script could not reach Danbooru to find out. It was held back so it isn't duplicated. | Check your connection, then **Retry**. |
| `(server state unverified)` after an entry | The request failed in a way that leaves it unknown whether the note was saved. | **Retry**. The script checks before sending again. |
| `⚠️ Can't check the server — try again` | Same situation, at the start of a Confirm. | Check your connection and Confirm again. |
| `Nothing left to retry` | Everything that failed has since been resolved. | Nothing. |

## Questions

**The 📝 button isn't there.**
The script runs only on post pages (`/posts/{id}`). Check that your userscript manager shows it as enabled for `danbooru.donmai.us`. The button also hides while you type in a text field, while Danbooru's own note tool is open, and while a window of the Personal Favorite Pages script is open. See [When the button hides](The-Interface#when-the-button-hides).

**Do I need a Danbooru account?**
Yes. The script uses your existing Danbooru login. It has no login of its own and asks for no extra permissions. Without a logged-in account that is allowed to edit notes, Danbooru answers `HTTP 403`.

**I typed a note, but Confirm says there is nothing to send.**
A new box is only pending after **Commit** (or after you tap another box, which commits it for you). Open the box and tap Commit.

**What do the colors on the floating button mean?**
Orange with a number: that many changes are waiting for ✓ Confirm and are not on the server. Green: everything was just sent. See [What the button tells you](The-Interface#what-the-button-tells-you).

**Does the 5000-character limit include formatting?**
Yes. Danbooru stores the note with its markup, so tags such as `<b>` and `<span style="…">` count. Line breaks count as 2.

**Why can't I select another box?**
The current note is over 5000 characters. Shorten it and Commit, or Cancel, or Delete it. Until then the script keeps it selected so the long text can't be sent by accident.

**I tapped next to a box and it got selected instead of a new box being made.**
A tap within 24 px of a box selects it, because small boxes are hard to hit. Tap the **+** in the dashed outline to create the new box there, or zoom in so the spot is farther from the box on screen. See [Taps near a box](Working-with-Notes#taps-near-a-box).

**A list of notes popped up when I tapped.**
Your tap was about equally close to two or more boxes, so the script asks instead of guessing. Tap a row to see its box, tap it again to edit, or pick **+ New note here**. A tap outside the list closes it.

**A small box suddenly got bigger when I touched its corner.**
A resize can't go below 48 px on screen, so a box that looks smaller than that jumps to 48 px. Undo it with ↶, zoom in until the box is at least 48 px on screen, and resize there. See [The smallest size](Working-with-Notes#the-smallest-size).

**The box stops growing when I pull the resize handle.**
The handle has reached the image edge. A box can't leave the image, and pulling further no longer moves its other sides.

**Aa is dimmed and the style panel won't open.**
Either nothing is selected, or your selection cuts through a tag between two pieces of text, or takes only half of a tag pair with text on both sides. (Tags hanging off the ends of a selection are left out for you, so a selection that is a character off is fine.) Tap Aa and a message says which. For a selection that cuts into a tag, hold the dimmed Aa to see which parts are note text, then select only those. See [What you can select](Working-with-Notes#what-you-can-select).

**I picked another font, size or color and the text didn't change.**
Before v6.1.0 the style panel put a new span around the old one, and the old one inside won. Update the script. In a note styled that way, select the text and choose the value again: v6.1.0 takes the same setting out of the parts inside the selection. **Default** takes it out of all of them.

**I picked `slab sans` (or another two-word font) and it didn't stick, or the tag broke.**
Fixed in v6.1.0. Older versions wrote these fonts in double quotes inside the `style="…"` attribute, which ended it early. A note saved that way may show something like `<spanslab sans"" …>` in its text: remove it and choose the font again.

**I tapped the image to close a note and my changes stayed. How do I throw them away?**
Since v6.0.1 a tap on the image closes the note **keeping** what you did, like Commit. Tap the box again and use ↶ to step back. To leave without keeping changes, use **Cancel** or `Esc` instead of tapping the image.

**The eyedropper picked the wrong color.**
It takes the color of the exact spot you tap. Tap ↶, zoom in, and tap a plain part of the bubble between the letters.

**A message is covering something I want to tap.**
Tap the message. It closes at once and nothing else changes. Then tap what was under it.

**Swiping on a note scrolls the page instead of moving the note.**
That is intended on touch and pen. Tap the box to select it, then drag.

**I deleted a box by mistake.**
If the popover is still open, tap ↶. If it is closed, tap the box (now red and dashed) and tap ↶. A brand-new box that was never committed can't be brought back.

**Preview always fails.**
Versions before 5.1.2 stopped working with Preview after a change on Danbooru's side. Update the script. See [Installing and Updating](Installing-and-Updating).

**The page zooms in when I tap the text field (iPhone), or the popover runs off the screen.**
Both were fixed in 5.1.0. Update the script.

**I gave a note a color and round corners, but on Danbooru it looks like any other note.**
Box settings are drawn only on a post with embedded notes turned on. Send again with the **Embed notes** switch on in the Confirm popover. See [The Embed notes switch](Confirm-and-Sending#the-embed-notes-switch).

**The Embed view shows a color, but Danbooru draws its default one.**
The color in the note is see-through (an `rgba()` or 8-digit value typed by hand). Danbooru ignores those. Pick a solid color in **Box › Color**.

**I turned a note and it moved.**
Its corners would have reached past the image, where Danbooru pushes a turned note back and marks it out of bounds. The script moves it in by as much as needed, and moves it back when you turn it back. See [Rotate](Embedded-Notes#rotate).

**A turned note won't go all the way to the edge.**
Same reason. A turned note has to keep its corners inside the image, a few pixels short of the right and bottom edges.

**The text I just typed is pale in the Embed view.**
The script is waiting for Danbooru's rendering of it. It turns solid within a second or so. If it stays pale, the request failed; it is tried once more by itself, and typing again asks again.

**Order is dimmed.**
No other note overlaps the selected one, so there is nothing to order.

**The Edge slider is gone from Box › Color.**
The box has a gradient: a soft edge and a gradient don't go together. Switch the gradient off (the square button at the start of that line) and the slider comes back.

**The HEX field says `page`, and Edge and Gradient are off.**
The box takes the page's own background (you picked a see-through spot with the eyedropper). Danbooru doesn't allow a theme color in an edge or a gradient. Pick a swatch or type a color, and both come back. See [Page background](Embedded-Notes#page-background-v65).

**Before v6.5 the eyedropper said `Couldn't read the image` on a picture with a see-through background.**
It found no color there. Since v6.5 such a spot gives the box the page's background instead.

**The Gradient switch is off and says `custom gradient`.**
The note's text has a gradient written by hand in a form the switch can't read, such as an angle or more than two colors. It is left as it is. Change it in **Text › Edit**.

**A row says `Custom … — edit … in the text` and its controls are off.**
The note has a value written by hand that the row can't read. The script never rewrites what it can't read. Change it in **Text › Edit**.

**Why does Apply to others change other people's notes?**
It adds an empty box to every note on the post that has none, so all of them are drawn alike once the post has embedded notes. Their text is not touched. It asks first, one ↶ undoes it, and the Confirm summary shows the count as `Box added` before anything is sent.

**Can I change only the translation tags?**
No. Confirm needs at least one note change. Use Danbooru's own tag editor for tags alone.

**Is my work safe if the browser closes the tab?**
Unsent work on a post is kept as a draft for 24 hours. See [Drafts and Recovery](Drafts-and-Recovery).

**What does the script store, and where does it send data?**
It stores the button position, drafts and your saved box looks in your browser and talks only to Danbooru. Details are in the README under [Storage & Privacy](https://github.com/AkaringoP/Danbooru-Mobile-Note-Assist#storage--privacy).

**I found a bug.**
Open an [issue](https://github.com/AkaringoP/Danbooru-Mobile-Note-Assist/issues) with the script version (shown at the bottom of the note popover), your browser and device, and the steps that lead to the problem.