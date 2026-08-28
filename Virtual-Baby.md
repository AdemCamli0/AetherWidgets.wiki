# 👶 Virtual Baby

A virtual baby that roams along the bottom of your screen. It has needs you must care for, games to play, difficulty modes, and even a medkit that can rescue it when things go wrong.

![Virtual Baby](images/baby.png)

## How it works

The baby is split across **two small windows** so it never blocks your desktop:

- **The sprite** — a tiny borderless window showing only the baby itself. The app moves this window along the bottom of your work area as the baby walks, so it only ever covers the sprite. Right-click it for its own menu (pin + visibility).
- **The control panel** — a regular widget that runs the simulation and shows the care/game controls. It's draggable, pinnable, and resizable like any other widget.

The two windows open and close together as a unit. The baby stays visible above your other widgets while everything remains below normal windows and desktop icons.

## Needs & health

The baby has **five needs** plus **health** and **growth**, shown as circular gauges (icon in the middle, percentage beneath, progress ring around):

| Need         | Drains from full in ~ |
| ------------ | --------------------- |
| 💧 Thirst    | 3 hours               |
| 🍗 Hunger    | 4 hours               |
| 😊 Happiness | 3.5 hours             |
| ⚡ Energy    | 5 hours               |
| 🧼 Hygiene   | 8 hours               |

_(at normal difficulty)_

- When a need hits **zero**, the baby's health starts dropping.
- Reaching **zero health** kills the baby — but you can revive it from the widget.
- While every need is comfortable, the baby slowly **grows** and regains health.

## Care actions

- 🍽️ **Feed** — restores hunger
- 🥤 **Water** — restores thirst
- 🛁 **Wash** — restores hygiene
- 😴 **Sleep** — restores energy (0 → 100 in ~2 minutes)

## Games

Six play variants, each with a different feel:

| Game          | Feel                                     |
| ------------- | ---------------------------------------- |
| 🎈 Balloon    | Gentle                                   |
| ⚽ Ball       | Energetic (works up hunger & thirst too) |
| 🧸 Teddy bear | Calm and cheap                           |
| 🎵 Music      | Dance                                    |
| 🧱 Blocks     | Focused                                  |
| 🪁 Kite       | Outdoor                                  |

Games raise happiness but spend energy (and sometimes hunger/thirst), so balance play with care.

## Difficulty

Three modes scale how fast needs drain and health drops:

| Mode      | Need decay | Health decay | Time to fully grow |
| --------- | ---------- | ------------ | ------------------ |
| 🟢 Easy   | half speed | slower       | ~2 days            |
| 🟡 Normal | baseline   | baseline     | ~3 days            |
| 🔴 Hard   | 2× speed   | 1.5× faster  | ~4 days            |

## Offline decay

While the app is closed, needs keep decaying (capped at 7 days). The baby **never dies offline** — it waits in a critical state instead, so you always get a chance to save it when you return.

## 🩹 Medkit auto-rescue

The baby carries a **medkit** — a single automatic rescue:

- It **charges** while the baby's health is at least 50 (full charge in ~2 hours).
- Once full, it's **consumed the moment health hits zero**, restoring health to 60 and lifting every need to 40.
- It works **while the app is closed too**, so the baby has one chance to survive when you're away.
- Capacity is **exactly one** — no stockpiling.
- The HUD shows the medkit's charge next to the age (🩹 with the charge %, or ✓ when ready), a notification fires when a rescue happens, and the charge resets after a manual revival.

## Naming & outfit colors

- **Name your baby** — click its name in the control panel header to rename it (up to 24 characters). Notifications are personalized with the name you gave it.
- **Outfit color** — the baby's onesie follows the baby widget's own accent color. Right-click the baby sprite for a row of outfit color swatches (or use the panel's Style menu), with a default option that keeps following the global accent.

## Pin & visibility

- **Pin** applies to the whole pair — pinning from either the sprite or the control panel keeps both windows on top together.
- **Visibility controls** in each right-click menu let you hide the control panel (only the baby shows) or hide the baby (only the panel shows). At least one window always stays visible so the pair can never be lost, and the visible sibling always has a menu item to bring the other one back.
- A freshly opened baby pair always starts with both windows visible.
- The sprite pauses walking while its menu is open so it doesn't drift.

---

_Back to [[Home]] · See also [[Notifications]], [[Customization]]_
