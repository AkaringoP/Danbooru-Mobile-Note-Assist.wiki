Nothing you do in Edit mode reaches Danbooru until you confirm. This page covers that step.

<img width="278" height="308" alt="The Confirm popover" src="https://github.com/user-attachments/assets/302dd6a5-3b84-4529-a2a7-531b4e413d41" />

## Steps

1. Tap the floating button, then **✓ Confirm**. (On a keyboard: `Shift + Enter`.)
2. The **Confirm popover** opens. Its first line is the **send summary**, for example `New 3 · Edited 2 · Moved 1 · Deleted 4`. Each kind has its own color: **New** green, **Edited** amber, **Moved** blue, and **Deleted** red and bold. Check it: a box you moved by accident or a deletion you didn't intend shows up here before anything is sent.
3. Set the [translation tags](#translation-tags) if they are shown.
4. Tap **Submit**. **Cancel** sends nothing and leaves you in Edit mode.

The summary counts only what will really be sent. A new box you never committed is not included.

The popover follows Danbooru's theme. On a light theme (Light, Pumpkin Spice, or Auto on a light system) it has a light background, black text and black counts, and the labels use darker shades of the same colors. On a dark theme it is dark with white counts.

With nothing to send, you get `No changes to confirm` and no popover.

## Translation tags

If you added or deleted notes, or changed any text, the popover shows four switches. If you only moved or resized boxes, it shows just the summary.

| Switch | Danbooru tag | Use it when | Linked behavior |
|---|---|---|---|
| **Translated** | [`translated`](https://danbooru.donmai.us/wiki_pages/translated) | All the text is translated. | Turns the other three off. |
| **Translation request** | [`translation_request`](https://danbooru.donmai.us/wiki_pages/translation_request) | Text still needs translating. | Independent. |
| **Check translation** | [`check_translation`](https://danbooru.donmai.us/wiki_pages/check_translation) | A translation should be reviewed by someone more fluent. | Turns Translation request on. |
| **Partially translated** | [`partially_translated`](https://danbooru.donmai.us/wiki_pages/partially_translated) | Some of the text is translated, some is not. | Turns Translation request on. |

The switches start from the post's current tags. Only the tags you change are sent, and they are merged with the post's tags the way Danbooru's own edit form does it. A tag another editor changed in the meantime is kept.

Confirm needs at least one note change. To change only the tags of a post, use Danbooru's tag editor.

## While it sends

The floating button shows ⏳ and the page is locked. Requests go out one after another, each with a 20-second limit.

## When everything is saved

A `✓ Saved` message appears, the floating button turns **green**, and the page reloads with your notes in place.

## When something fails

An error window lists each change that failed, with Danbooru's own reason where it gave one, for example `Note must be inside the image`. Changes that succeeded are already saved.

- **Retry** sends what is still pending.
- **Cancel** closes the window and keeps you in Edit mode. The failed changes are still on their boxes, so you can fix them and Confirm again.

### Notes are not duplicated

If the answer to a request is lost (connection dropped, timeout, server error), the note may or may not have been saved. Before sending such a note again, the script looks at the post's notes on the server:

- If the note is there, the script adopts it instead of creating a second copy. Anything you changed afterwards is sent as an edit.
- If the server can't be reached to check, new notes are held back and listed as `not re-sent — the server could not be checked`. Edits, deletions and tags are still retried, because repeating them is harmless.

This also holds if you tapped Cancel, restored a draft, or edited the note in between.

### Rate limits

Danbooru limits how fast an account can make changes. When it answers "too many requests", the script stops the batch at once and lists the rest as `Skipped — rate limited`. Wait about a minute, then **Retry**. Sending more requests while limited only makes the wait longer, which is why the script stops.

### Timeouts

A request that gets no answer in 20 seconds is treated as failed and appears in the error window with **Retry**.
