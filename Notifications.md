# 🔔 Notifications

AetherWidgets sends **native Windows notifications** (via `tauri-plugin-notification`), with an in-app toast fallback so alerts are always visible.

## Who sends notifications

- 🍅 **Pomodoro** — when a work session or break ends
- ₿ **Crypto** — one-shot price alerts (above/below thresholds)
- 🕐 **Clock** — the daily alarm
- 👶 **Virtual Baby** — care events and medkit rescues

Each toast shows **which widget it came from** — the title is prefixed with the widget's icon and name (e.g. "🍅 Pomodoro — Work session complete"). For the baby, the title is personalized with the name you gave it.

## Notification preferences

Open the Control Panel settings menu → **Notifications**:

| Setting                    | Options                                                          |
| -------------------------- | ---------------------------------------------------------------- |
| **Alert sound**            | Chime / Alarm / None (with a live preview)                       |
| **Sound duration**         | 3 / 5 / 10 / 30 seconds                                          |
| **Repeat until dismissed** | Keeps the alert sound ringing until you interact with the window |

Preferences are persisted and synced across all widget windows.

## Why you always see an alert

- **In-app toast** — a visual toast renders inside the widget window itself, so the alert is always visible regardless of the OS notification state (Focus Assist, etc.). It auto-dismisses after the configured duration or on click.
- **Audible sound** — a synthesized sound plays so alerts are noticeable even when Windows suppresses the toast.
- **Native toast** — still sent as best-effort and works in production builds.

---

_Back to [[Home]]_
