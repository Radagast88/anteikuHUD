# anteikuHUD — feature overview

**HUD for Broken Ranks**: loot, profit, timers, market prices, statistics and maps in a single
overlay on top of the game. The program reads network traffic (Npcap) and never touches
the game client's memory.

[Русский](README.md) · **English** · [Polski](README.pl.md)

**Version 4.7.0** · Windows 10/11 · [Download the installer](https://github.com/Radagast88/anteikuHUD/releases/latest)

---

## At a glance

- **Loot and money.** Profit and expenses per run, market prices, breaking items into shards
  and melting them into essences.
- **Timers.** Champions with a respawn window, events as circles, battle phase and status lamp.
- **Statistics.** Rares, artifacts, T series, bosses and fights; separate analytics with charts.
- **Helpers.** Maps with markers, gear sharpening, 8 in-game helpers and trainers.
- **All local.** Your own database next to the program, BrokenHud import, auto-update.

---

## 1. Capture and main window

On the first launch pick **"Capture device…"** — the adapter the game traffic goes through.
VPN adapters are marked with a badge. You need **Npcap** and must run **as administrator**.

![Main window](images/hud.png)

The main window has nine tiles: **Gold, Profit, Expenses, Instances, Exp, Psycho, Rating,
Streak, Rar**. The profit, expenses, instances, rating, streak and rar tiles open their own
windows; gold, exp and psycho are indicators only. Four tiles (**Profit, Expenses, Streak,
Rar**) can be moved into a compact strip at the screen edge — the set is changed with a right
click.

The header holds: the capture dot (hover — status and server), login snapshot indicator,
menu, quick launch (Storage, Catching champions, Chats, Market, Maps), a gear with window
settings and the **HUD scale**, an eye (element visibility) and help.

Modes: **"Header at the bottom"** (mirrored window) and **"HUD strip at the edge"** are
mutually exclusive; **"Follow the game window"** applies to both the window and the strip.

**Ctrl+F2** — hide/show the HUD. **Ctrl+F3** — hide all event timers except those starting
within 15 minutes (running long events stay); press again to bring them all back.

## 2. Statistics

![Statistics](images/stats.png)

Five tabs: **Rares, Artifacts, T series, Bosses, Fights**. In rares the right panel shows
names, ornaments and durability. Filters by period, character and tier. Right-click a rare
or artifact row to add it to favorites.

## 3. Analytics

![Analytics](images/analytics.png)

Seven tabs: **Overview** (KPI cards and two charts, data since 18.11.2026), **Summary, Runs,
Totals, Expenses, By item, Arena**.

## 4. Market and profit

![Market](images/market.png)

Sections **All, Items, Drifs, Orbs, Favorites**. Six currency items are shown as tiles:
price in gold and platinum, percentage change, sparkline and history. Any item can enable
**"Notify on price change"**; the **"In gold at the rate"** switch converts sums to gold.

The **"Details"** card in profit counts quantity, price per piece and total — in gold,
platinum, shards and essences, with and without the inhibitor. The same card offers
**"Break into shards"**, **"Melt into essences"** and **"Sell on the market"**. Profit opens
as a window with category groups; expenses open in a separate window.

## 5. Goals, favorites and notifications

![Goals](images/goals.png)

Goals for gold, psycho and shards sit under the HUD, and the ETA to a goal is in the rating
tooltip. The item goal shows how much is collected and how much is left; the event counter
counts drops during an event. Reaching a goal and a favorite drop are accompanied by a sound.

**Favorites** is a separate window with Items, Orbs, Drifs, Rares tabs and bulk
"Mark/Unmark visible". On a drop the lamp flame lights up.

![Notifications](images/notifications.png)

The **notification palette** has 15 categories: common loot, rare, set, epic, synergetic,
orbs and drifs, gathering, expense, market rise, market fall, charge, low stock, drif level,
chat, champion. Toast settings: enable, separate instance and battle notifications, icon
size, background, lifetime, colored border, hover highlight and name.

**Sounds** — 15 signals with their own file and volume: rare for me/party, epic for me/party,
yellow phase, favorite, five goals (gold, psycho, shards, items, event), four events
(15 minutes, 5 minutes, start, end). There is a master volume, a test button and "Clear all".

## 6. Storage and backpack

![Storage](images/storage.png)

Chest tabs and the **Backpack**; sections Favorites, All, Equipment, Drifs, Orbs, Items with
search, pages and a bound marker. **"Equipped"** exists only in the backpack: the number
of known equipped items and their charges. Charges are counted after every fight and round,
survive relogging and character switches, and an unfinished run waits 24 hours; there is
a checkbox for charge notifications.

**"Low stock"** — rules per item or group, "Sum" or "Pairs" mode, a threshold. Only chests
are counted, the bubble is sticky, and a right click hides it until the stock is restored.

## 7. Assembly

![Assembly](images/assembly.png)

Tabs **Drifs, Orbs, Synergetics, Worling Souls**. For the Worling there is a helper:
the grave sequence 1–6, stones and essences spent, recalculated on a mistake.

## 8. Catching champions

![Champions](images/champ_tracker.png)

Four tabs: **In progress, Favorites, All, Autofix**. Clicking a tile starts or restarts
the timer. After it fires a green **"RESPAWN M:SS"** appears — the remaining respawn window,
and 5 minutes before — a "Respawn soon!" warning.

**★** — favorites: after a kill the program asks whether to start the timer. **"A"** —
autofix: autostart only from the autofix list. There is a name filter, closing with Esc,
and two tile copies for doubled champions.

## 9. Maps

The window shows the current location map with markers for portals, NPCs, items, enemies,
info and your own. Markers are filtered by type, labelled, and searched across all maps.
The wheel zooms, dragging pans, right click copies coordinates or adds a marker. There is
a full-screen mode.

Your markers are grouped, exported and imported (add or replace with a backup), and deleted
in bulk. A ready marker catalog is loaded from jsDelivr. Map images come as a separate patch —
without it the window offers to download them.

## 10. Chat

![Chats](images/chat.png)

The master switch **"Record and process chat"** is off by default. The log is written to
`chat_log.txt` next to the program, with an "All history" mode.

Filter by channels, characters and ignore; ignored messages still go to the file. Trigger
words are enabled one by one. Right click copies the nick, the message or everything. There
is autoscroll and an unread counter; while the window is open, notifications count as read.

## 11. Events, battle phase and lamp

![Events](images/events.png)

Events are shown as circles: the window adjusts to their size, timers are sorted by remaining
time, layout can be vertical or horizontal, and opacity is set separately for the window,
background and icon. Wendigo and Hawk extend automatically. **Ctrl+F3** hides extra timers.

**"Event notifications"** is an alarm for Hawk and Wendigo: any number of reminders N minutes
before or after the start, a custom file or a preset, repeated every cycle.

**"Battle phase"** shows "FIGHT", "END" and a temporary "DROP". The lamp glows purple on
a fight, yellow on the fight end, green on END, rarity color on a drop, and flame on
a favorite. You can tune opacity, width, lifetime and status sets; the window can follow
the game or stick to the top edge of the monitor.

## 12. Helpers, trainers and sharpening

**Eight helpers**, each a separate window with its own position and scale, enabled by
checkboxes; a disabled helper does not read packets:

- **Draugul City — items** (T4) and **Ivravul City — items** (T3) — which items to carry.
- **Cipher (haradot cabinet)** and **Setkhos bedroom — colours**.
- **Tarul: symbols** — kill order, **Hvar: tables** — three bonuses and pack marking.
- **Mushrooms** — 20 rock mushrooms, counter in the notification bar.
- **Sidrag — boss stages** — four buttons with click-through images.

**"Sidrag Trainer"** — three stages with free navigation: symbols and digits, panel and
arena, summons.

**"Antes' Tap"** — sharpening worn equipment and a simulator. The "Equipment" tab shows
sharpening now, at +10 and at +20, the 0…+20 bar, the next step with resources, durability
and a level table with chance, price, flask, inhibitor, attempts and gold. The simulator runs
1000 attempts and averages the cost per finished item. Durability decides the reset, reol
gives +20 durability, essence +10 chance, inhibitor raises the chance to the base value,
and dvigg doubles the mega-upgrade chance.

## Combat and instance windows

Participants with nicks and tooltips: exp, psycho, gold and what dropped during the fight
or instance. The instance window docks to the HUD. External loot bubbles are drawn to the
right of the window (to the left in mirrored mode); if the window is hidden, a compact
panel without a header remains. Right click closes the window.

## Settings and data

- Three languages: Russian, English, Polish.
- 19 background tints and 15 textures, cursor settings.
- Import a **BrokenHud** database (detected by FightEquipment, boss fights only, with
  a summary) or your own database, merge characters, filter nicks in lists.
- Automatic check for and download of a new version.
- "Economy: feed" is available only in Debug builds and does not ship in releases.

## Installation and system requirements

- Windows 10/11 x64.
- **Npcap** — for traffic capture.
- Run as administrator.

The installer is attached to releases; the database and settings are preserved on update.

## Status

The program is under active development. Bugs and suggestions go to
[Issues](https://github.com/Radagast88/anteikuHUD/issues).
