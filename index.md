---
title: MemoryBuddy — Privacy Policy
---

# MemoryBuddy — Privacy Policy

**Last updated:** 2026-04-27

## Short version

MemoryBuddy does not send any of your data anywhere. There are no servers, no accounts, no analytics, no telemetry, no remote sync. Every piece of data the extension touches stays on your machine, in your browser's local storage. Uninstalling the extension deletes it all.

## What data the extension accesses

In your browser, only:

- The URL, title, and favicon of every tab you have open. Used to display in the popup, in the archive page, and inside snapshots.
- The "last active" time of every tab. Used to decide which tabs are idle.
- Tab group titles, colors, and collapsed state. Used to preserve groups when restoring snapshots or archived windows.
- The browser's reported free system RAM, via `chrome.system.memory.getInfo()`. Read once per minute, used to decide whether to escalate the discard tier. The value is consumed and discarded.

## Where the data goes

Nowhere off your machine.

- All durable data is stored in `chrome.storage.local`, which lives inside your browser profile on your disk.
- Transient data (the live tab cache used for closed-window capture) is stored in `chrome.storage.session` and cleared on browser restart.
- No outbound network requests are made by the extension to any server controlled by the developer.

The one form of network activity the extension performs: fetching favicons from the same websites you are already visiting. Those fetches go to the websites themselves (not to any third party), are no different from what your browser already does, and the result is cached locally as a data URL.

## What you control

- **Export everything** as a JSON file: settings → "Export full backup now". File goes to your Downloads folder.
- **Import** a previously exported JSON file: settings → "Import backup file". You'll be asked whether to merge into existing data or replace it.
- **Clear individual stores**: there are separate buttons for clearing the favicon cache and clearing the corral. Snapshots and archives are deleted from the archive page (per-entry).
- **Uninstall** to remove all data.

## Opt-in features

These are off by default. None of them transmit data off your machine even when enabled.

- **Bookmark folder mirror**: when on, the extension writes one bookmark sub-folder per snapshot under the parent you choose (default: Bookmarks Bar). Rotates to a configurable maximum. Uses Chrome's built-in `chrome.bookmarks` API; your bookmarks, your computer.
- **Auto-export to Downloads**: when on, the extension writes a full backup JSON to your Downloads folder once per day or week (your choice). Same Downloads folder you use for everything else.
- **Notifications**: when on, browser notifications appear for events you enable (auto-discard, archive completion, RAM pressure, etc.). All notification text is generated locally.

## Permissions in plain English

- `tabs` — read tab info, listen for tab events, discard tabs, create restored tabs
- `storage` + `unlimitedStorage` — persist your data locally (the default 10 MB cap is too small for users with hundreds of tabs)
- `alarms` — run the periodic idle-check and snapshot timers
- `system.memory` — read system free RAM for tier auto-escalate
- `tabGroups` — capture and restore tab group titles, colors, and collapsed state
- `bookmarks` — only used by the opt-in bookmark mirror feature
- `downloads` — only used to save the backup JSON when you click "Export full backup"
- `contextMenus` — populate the right-click menu on the extension toolbar icon
- `notifications` — only used when you turn on notifications in settings
- `<all_urls>` (host permission) — required so the content script can inject the cached favicon on every site you visit; without it, the favicon-preservation feature doesn't work. The script only reads and writes a single DOM element (the favicon link tag).

## A note about exports and shared backups

When you click "Export full backup" the resulting JSON file contains every URL stored by the extension: archives, snapshots, closed-window records, the corral. URLs sometimes carry authentication tokens in their query strings (OAuth callbacks, password reset links, single-use share links, session identifiers).

Treat the exported file as sensitive:

- Don't paste it into public chat rooms, forums, or issue trackers.
- Don't upload it to file-sharing services without checking what's in it.
- Don't include it whole in support requests; copy out only the part you need.

The same applies to the debug log. Anything visible in the log is part of what gets copied when you hit "Copy".

## Third-party services

None.

## Changes to this policy

If anything substantive changes, the "Last updated" date above changes. The extension does not include a built-in changelog viewer for this page; check this URL for revisions.

## Contact

Open a GitHub issue at the project repository, or contact the developer through the contact email on the store listing.

---

## Limited Use Disclosure (Chrome Web Store)

The use of information received from Google APIs will adhere to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/user_data/), including the Limited Use requirements.
