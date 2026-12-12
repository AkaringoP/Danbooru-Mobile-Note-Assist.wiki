## Messages and what they mean

Messages appear at the bottom of the screen, or at the top while the note popover is in the way. They leave after 4 to 8 seconds, and a tap closes one sooner. See [Messages](The-Interface#messages). Versions before 5.3.0 word some of them differently, for example `Failed to load …`.

### While editing

| Message | Meaning | What to do |
|---|---|---|
| `⚠️ Over 5000 characters — shorten and Commit, or Cancel / Delete` | You tried to switch boxes while the current note is over Danbooru's limit. | Shorten it and Commit, or Cancel, or Delete. See [The 5000-character limit](Working-with-Notes#the-5000-character-limit). |
| `⚠️ Preview failed — …` | Danbooru refused to preview the note. The text after the dash is its reason. | Fix what the reason names. If there is no reason, check your connection and that you are logged in. |
| `Select the text to style first` | You tapped **Aa** with nothing selected. | Select text in the text field, then tap Aa. |
| `Select only the note text, not part of a tag` | You pressed **Aa** with a selection that starts or ends inside a tag, or takes half of a tag pair. | Hold Aa to see which parts are note text and select only those. See [What you can select](Working-with-Notes#what-you-can-select). |
| `Nothing to undo for this note` | ↶ has no earlier step for this box. | Nothing. |
| `⚠️ Image info unavailable — refresh the page` | The image's size could not be loaded, so a box can't be placed. | Reload the page and enter Edit mode again. |
| `⚠️ Image not on screen` | The image isn't visible where you tapped. | Scroll the image into view and tap again. |
| `⚠️ Couldn't load image info — try again` / `⚠️ Couldn't load notes — try again` | Entering Edit mode could not reach Danbooru. | Check your connection, then turn Edit mode off and on again. |
| `Danbooru's native note UI is active — close it first` | Danbooru's own note tool is open. | Close it, then turn Edit mode on. |
| `Discard all changes and turn off?` | You are leaving Edit mode with unsent changes. | **OK** discards them. **Cancel** keeps you in Edit mode so you can Confirm. |
| `Saved draft found (N notes). Restore your work?` | Unsent work from an earlier visit to this post was kept. | See [Drafts and Recovery](Drafts-and-Recovery). |

### While sending

| Message | Meaning | What to do |
|---|---|---|
| `No changes to send` | Nothing is pending. A new box counts only after **Commit**. | Commit at least one box, or change an existing note. |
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
Either nothing is selected, or your selection starts or ends inside a tag or takes only half of a tag pair. Tap Aa and a message says which. For a selection that cuts into a tag, hold the dimmed Aa to see which parts are note text, then select only those. See [What you can select](Working-with-Notes#what-you-can-select).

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

**Can I change only the translation tags?**
No. Confirm needs at least one note change. Use Danbooru's own tag editor for tags alone.

**Is my work safe if the browser closes the tab?**
Unsent work on a post is kept as a draft for 24 hours. See [Drafts and Recovery](Drafts-and-Recovery).

**What does the script store, and where does it send data?**
It stores the button position and drafts in your browser and talks only to Danbooru. Details are in the README under [Storage & Privacy](https://github.com/AkaringoP/Danbooru-Mobile-Note-Assist#storage--privacy).

**I found a bug.**
Open an [issue](https://github.com/AkaringoP/Danbooru-Mobile-Note-Assist/issues) with the script version (shown at the bottom of the note popover), your browser and device, and the steps that lead to the problem.