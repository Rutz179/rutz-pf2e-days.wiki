# Getting started

## Install
1. Foundry → **Add-on Modules** → **Install Module**.
2. Paste the manifest URL and install:
   ```
   https://github.com/Rutz179/rutz-pf2e-days/releases/latest/download/module.json
   ```
3. In your world → **Manage Modules** → enable **Rutz's Days Lite**.

Requirements: Foundry VTT v13–v14, any game system. Pathfinder 2e gets the most ([Game systems](Home#game-systems)). The interface follows Foundry's language (English or Korean).

## Opening the planner
- The **Rutz toolkit** group in the scene controls (a toolbox icon) has a calendar button: **Planner**.
- Beside it: **Today's weather** (a cloud) and, for the GM, **Deadline clocks** (an hourglass) and **Rutz module settings**.
- Macro: `game.rutzDays.open()`.

## Who sees what
- **Players** see the **Day plan** and **Calendar** tabs. They plan their own characters' days.
- **The GM** plans everyone's days, also sees **Edit activities**, asks for checks and advances time.
- The party is PF2e's party actor. Without one, or in another system, it is every character a player owns.

## First steps
1. Open the planner. Each party member has a row with an empty time bar.
2. Click an activity on the left: it goes at the end of the chosen character's day. Or drag it to any place in a bar.
3. GM: press **+1d** in the header. The clock moves a day, and a chat card shows what everyone did.

Next: [Day plan](Day-Plan)
