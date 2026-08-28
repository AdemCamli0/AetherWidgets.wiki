# 🧱 Layouts

Arrange your widgets with templates, saved layouts, and snapping.

## Layout templates

Open the Control Panel settings menu → **Layouts** to apply one of three pre-made templates (computed against your primary monitor's actual size):

| Template    | Description                  |
| ----------- | ---------------------------- |
| **Default** | Three right-anchored columns |
| **Compact** | Two columns at minimum sizes |
| **Minimal** | Floating centered rows       |

Applying a layout moves open widget windows immediately and persists the positions of closed widgets too.

## Saved layouts

- **Save** the current arrangement as a named custom layout (stored in localStorage).
- **Re-apply** or **delete** saved layouts later.

## Import / export

Layouts can be **exported to a JSON file** and **imported back**, making arrangements easy to back up or move between machines.

## Snapping

- **Widget-to-widget snapping** — while dragging, a widget magnetizes to the edges and centers of other open widgets (within 10px) and can dock directly against them, so widgets sit neatly side by side. Widget snapping takes priority over grid snapping per axis.
- **Snap to grid** — a toggle in the Control Panel settings menu that aligns widgets to an 8px grid while dragging.

## Position & size persistence

Widget windows remember their position and size across restarts. Saved positions are only restored if they're still on a connected monitor, so unplugged displays don't strand widgets off-screen.

## Exact size input

Right-click a widget → **Resize** to open an inline width × height editor. Values are clamped to the widget's minimum size and the size of its current monitor, with a "Reset to default" button.

---

_Back to [[Home]] · See also [[Customization]]_
