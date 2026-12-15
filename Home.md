**Danbooru Mobile Note Assist** is a UserScript that adds a touch-friendly translation note editor to [Danbooru](https://danbooru.donmai.us/) post pages. Enter Edit mode, drop a box on every speech bubble, type the translations, and send them all with one **✓ Confirm**. From v6.0 it also styles **embedded notes**, the ones drawn on the image, without any HTML to type.

This wiki is the user manual. To **install** the script, or to learn the basic loop in seven steps, start with the [README](https://github.com/AkaringoP/Danbooru-Mobile-Note-Assist#readme). The install link there is the only official copy.

## Pages

| Page | What's in it |
|---|---|
| [The Interface](The-Interface) | The floating button and its gestures, the arc menu, Idle, Edit and Embed, moving the button. |
| [Working with Notes](Working-with-Notes) | Creating boxes, the note popover, the 5000-character limit, style markup, moving and resizing, box colors. |
| [Embedded Notes](Embedded-Notes) | The Embed view: covers, box color, corners, rotation, order and presets, text size, font, mirror and shadow, the Embed notes switch. |
| [Confirm and Sending](Confirm-and-Sending) | The send summary, the Embed notes switch, translation tags, what happens on success and on failure, Retry, rate limits. |
| [Drafts and Recovery](Drafts-and-Recovery) | What is saved if the tab is killed, the Restore prompt, when a draft is discarded. |
| [Desktop and Mobile Tips](Desktop-and-Mobile-Tips) | Keyboard shortcuts, drag-to-create, pinch zoom, working next to Danbooru's own note tool. |
| [Troubleshooting and FAQ](Troubleshooting-and-FAQ) | What each message means and what to do about it; common questions. |
| [Installing and Updating](Installing-and-Updating) | Requirements, updates, the `build` and `testbuild` channels, checking your version, uninstalling. |

## How the script works, in one paragraph

Danbooru's own note tool saves each note the moment you press Save. This script keeps your work on your device instead: boxes you create, edit, move or delete are only **committed locally** (green boxes) until you tap **✓ Confirm**, which shows a summary of what is about to be sent and then sends everything in one batch. While anything is waiting, the floating button glows orange and shows how many changes are pending.

## Where things live

- **Install link, privacy, compatibility, license:** the [README](https://github.com/AkaringoP/Danbooru-Mobile-Note-Assist#readme).
- **What changed in each version:** the [CHANGELOG](https://github.com/AkaringoP/Danbooru-Mobile-Note-Assist/blob/main/CHANGELOG.md).
- **Bugs and requests:** the repository's [Issues](https://github.com/AkaringoP/Danbooru-Mobile-Note-Assist/issues).
