# Layout Switcher

`StowLayoutSwitcher` lets each player pick between several stow layouts, for example a hip belt, a chest rig or a back mount. Each layout is a complete stow setup of its own; the switcher keeps only the chosen one active.

## Setting it up

1. Build each layout as its own `PlayerStowPointManager` on its own GameObject, with its whole stow hierarchy (stow points, keys, tracking connector) under it. See [[Setup]].
2. On each manager, set **Layout Name** and, optionally, **Preview Image** (under the **Layout Menu** header). If you use the Udon Combat System, the **Bake Preview** button under **Preview Image** renders one for you (greyed out when the Combat System isn't installed), or use **Tools > UCS > Bake All Stow Layout Previews**. The picture shows the layout's pockets from behind, so the player's right is on the right.
3. Add a `StowLayoutSwitcher` to an object outside every layout (it must stay active when a layout is turned off). Drag the managers into **Layouts** and set **Default Layout** to the index that should start.
4. Wire a menu (below).

## Fields

| Field | What it does |
|---|---|
| **Layouts** | One `PlayerStowPointManager` per layout. |
| **Default Layout** | Index used before the player has a saved choice. |
| **Preview Image**, **Name Label**, **Counts Label** | Optional menu widgets. They show the active layout's picture, name and pocket count per size (`XS x3   S x2   L x1   XL x0`), which is what desktop players care about instead of a picture. |
| **Changed Event Targets**, **Changed Event Name** | Behaviours sent `OnStowLayoutChanged` after every switch, for custom menus. |
| **Persist Choice**, **Player Data Key** | Saves the layout index with VRChat Persistence as a PlayerData int (`UdonStow_Layout`) and restores it on rejoin. |

## Wiring a menu

Point UI Buttons' On Click at the switcher:

| Method | Use |
|---|---|
| `NextLayout()`, `PreviousLayout()` | No arguments, so a Button can call them. They wrap around. |
| `SelectLayout(int index)` | From your own Udon code. |
| `GetLayoutCount()`, `GetCurrentLayout()`, `GetActiveManager()` | Read the current state. |

## What happens to stowed items

When the layout changes, the new layout is switched on, then each stowed item is moved into the first free pocket of the new layout that fits it. Items that fit nowhere are let go. The player's left / right handed (mirror) choice carries over to the new layout.

Switching is local to the player. Other players see the items wherever they end up.

## Desktop HUD

The Udon Combat System's `UCS_StowHud` hotbar can follow the switcher: assign the switcher to the HUD's **Switcher** field and add the HUD to the switcher's **Changed Event Targets**. The hotbar then rebuilds its tiles for the new layout after each switch. See [Stow Hotbar](https://github.com/Toly65/Udon-Combat-System/wiki/Stow-Hotbar).
