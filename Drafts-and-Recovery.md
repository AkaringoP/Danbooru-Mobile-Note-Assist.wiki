Phones close background tabs without asking. So that an hour of boxes isn't lost with them, the script keeps a **draft** of your unsent work in your browser.

## What is saved, and when

- The draft holds your unsent work on **one post**, from either view: new boxes and covers, edits, moves and deletions, and the [Embed notes switch](Confirm-and-Sending#the-embed-notes-switch) if you changed it.
- It is saved when the page goes to the background, is closed, or is about to be reloaded. Nothing is saved while you are simply working.
- It stays in **your browser only** (`localStorage`). It is never uploaded.
- It expires after **24 hours**. Expired drafts for any post are cleaned up the next time you open a post page.

## Getting your work back

Open the same post again. A message appears:

> Saved draft found (3 notes). Restore your work?

- **Restore** turns Edit mode on and puts every box back as it was. It opens in the Edit view; switch to Embed from the arc menu if that is where you were.
- **Discard** deletes the draft.

## When a draft is discarded

- **After a successful ✓ Confirm.** The work is on the server, so the draft is no longer needed.
- **When you leave Edit mode** and choose to discard your changes.
- **When you answer "Leave"** to the browser's question about leaving the page with unsent changes. If you answer "Stay", the draft is kept.
- **After 24 hours.**

## Drafts and Confirm

The draft keeps being saved while the Confirm popover is open, because nothing has been sent yet. It is cleared when the first request goes out.

If sending fails partway and you close the error window, the next draft also remembers which new notes may already be on the server. After a Restore, the next Confirm checks for them first, so they are not created twice. See [Notes are not duplicated](Confirm-and-Sending#notes-are-not-duplicated).

## Limits

- A draft belongs to one browser on one device. It does not follow you to another device.
- Clearing site data for `danbooru.donmai.us`, or using a private window, removes drafts.
- A draft is a safety net for interruptions. ✓ Confirm is the only thing that saves your work to Danbooru.
