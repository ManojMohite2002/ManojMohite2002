# AURA · A Windows assistant for everyday tasks

I built AURA to explore what a desktop assistant should remember after you close a window. A reminder needs to survive a refresh. A passing conversation can disappear.

## Try the idea

| Example request | What happens |
| --- | --- |
| “Remind me to stretch in 1 minute” | The local reminder service schedules a notification. |
| “Remember that I prefer evening walks” | AURA saves a preference in the current profile. |
| “What do you remember?” | You can inspect the saved entries. |

## How it works

The Windows app uses WebView2 for its interface and a Node.js service for reminders. A tray shortcut brings the assistant back with **Ctrl + Alt + A**. Local Windows dictation supports voice input.

## Three design decisions

- **Closing the window.** The assistant can stay in the tray. Timely reminders still depend on an awake computer and an active Windows session.
- **Keeping conversations separate.** Chat clears on refresh. Saved memories persist in unencrypted local storage, so they’re unsuitable for secrets.
- **Connecting to LifeOS.** An optional local bridge lets [LifeOS](https://github.com/ManojMohite2002/LifeOS) use AURA for weekly coaching and text-based activity logging.

[Back to my projects](https://github.com/ManojMohite2002#selected-work)
