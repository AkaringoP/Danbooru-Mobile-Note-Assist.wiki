## Requirements

- A userscript manager: [Tampermonkey](https://www.tampermonkey.net/) (recommended) or [Violentmonkey](https://violentmonkey.github.io/).
- A Danbooru account that can edit notes. The script uses your existing login.
- A current browser. See [Compatibility](https://github.com/AkaringoP/Danbooru-Mobile-Note-Assist#compatibility) in the README.

## Installing

Use the install link in the [README](https://github.com/AkaringoP/Danbooru-Mobile-Note-Assist#install). It points at the `build` branch of the repository, which is the only official copy. Don't install a script with the same name from anywhere else: a userscript runs with your Danbooru login.

## Checking your version

Open any note popover in Edit mode. The version is at the bottom right, for example `MobileNoteAssist v5.1.2`. Your userscript manager's script list shows it too.

## Updating

Your userscript manager checks for new versions on its own schedule and installs them from the same official link.

To update right away, either:

- use the manager's "check for updates" command, or
- open the install link again and confirm.

Reload any open Danbooru tabs afterwards.

What changed in each version is in the [CHANGELOG](https://github.com/AkaringoP/Danbooru-Mobile-Note-Assist/blob/main/CHANGELOG.md).

### If updates don't arrive

- **You installed a test build.** A manager only updates to a higher version number. If you installed a build numbered above the current release, reinstall from the official link.
- **You installed a very old version (v3.1.1 or earlier).** Those pointed at an address that is no longer used. Reinstall once from the official link.
- **The script is disabled, or the manager's update check is turned off.** Check the manager's settings.

## Channels

| Channel | What it is | For |
|---|---|---|
| **`build`** | The released version. This is what the install link and automatic updates use. | Everyone. |
| **`testbuild`** | The latest work in progress, published automatically before review. It installs as a separate script named "Danbooru Mobile Note Assist (dev)". | Testing a specific change on purpose. |

If you try `testbuild`, disable the released script while you do. Running both at once puts two editors on the page.

## Uninstalling

Remove the script in your userscript manager. It leaves a few small entries in your browser's storage for `danbooru.donmai.us` (the button position and any unexpired drafts, listed under [Storage & Privacy](https://github.com/AkaringoP/Danbooru-Mobile-Note-Assist#storage--privacy)). They do nothing without the script. Clearing the site's data removes them; that also signs you out of Danbooru.
