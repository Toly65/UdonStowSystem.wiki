# Setup

## Prefabs

The package ships three prefabs in `Packages/com.toly65.udon-stow-system/Prefabs`:

| Prefab | Use |
|---|---|
| `StowSystem (hide under map)` | The player-side rig. Drop one into the scene, out of sight. Contains the tracking, the stow point manager and its points. |
| `PlayerStowSphere` | A single stow point, for adding holsters to the rig above. |
| `StowablePickupExample` | A reference item showing how `StowableManager` + `StowablePickup` sit on a pickup. |

Dropping in `StowSystem (hide under map)` and one stowable item is the whole
minimum setup. Everything below is for customising it.

## Adding a stow point

**The quick way.** Select the `PlayerStowPointManager` and find **Setup Tools**
in its inspector. Pick **Hips** or **Chest**, **Right**, **Left** or **Centre**,
and a size, then press **Add Stow Point**. It places a `PlayerStowSphere` under
the right tracker, scales it to the size, adds it to the manager and gives it
the next unused number key. Move it where you want it afterwards.

**By hand.**

1. Add a `PlayerStowSphere` under either the **Hips** or the **Chest** transform
   of the `StowSystem` prefab. Those are the only two bones the package ships
   tracking for: `playerTrackingParenting` follows the hip and chest bones, and
   a point parented anywhere else will not follow the player.

   A stow point is just a trigger volume, so technically it can live anywhere on
   the player; you would just have to write the tracking for that bone yourself.
   Out of the box, pick whichever of the two is closer to where the holster
   should sit. Hips for belt, thigh, and lower-back points, Chest for shoulder,
   sling, and upper-back points.
2. Position it where it should sit relative to the player. It is scaled by
   avatar eye height at runtime, so author it for a 1.0m-eye-height avatar.
3. Add it to `PlayerStowPointManager.stowPoints`. The custom inspector pairs
   each entry with a desktop number key in `stowKeys`.
4. On the `StowPoint`, set:
   - **Size Class**: the largest `StowSize` this point accepts. An item is
     rejected if its `StowableManager.stowSize` is larger.
   - **Only Accept Stowable Pickups**: reject any pickup with no
     `StowableManager`.
   - **Target Renderer / Default Material / Active Material**: the highlight
     that appears when a valid item is near.

### Rings and grids of pockets

For an H3VR-style belt of pouches, use **Pocket Layout** under Setup Tools in the
manager's inspector. It adds a whole arc or grid in one click, and only one layout
at a time, so you can build a ring, then a second one for the other hip.

| Setting | Meaning |
|---|---|
| **Bone** and **Size** | Hips or Chest, and the size class of every pocket in the layout. |
| **Shape** | **Sphere** is the standard round pocket. **Upright Box** is a tall box that stays upright, for things that stand in a pouch such as magazines and grenades. |
| **Box size** | Upright Box only. **Box size from Size** (on by default) picks width, height and depth from the size class: extra small is 4 x 4 x 2 cm, a small flat box, small 12 x 22 x 12, large 18 x 40 x 18, extra large 24 x 55 x 24. Turn it off to set them yourself. |
| **Pockets per row** | How many pockets along the arc (1 to 8). |
| **Rows** | Stacked heights. 1 is a single ring; 2 or more makes a grid, for example 3 pockets by 2 rows. |
| **Centre angle** | Where the arc is centred, in degrees around the player: 0 is straight ahead, 90 their right, -90 their left, 180 behind. The default of 90 is the right hip. |
| **Arc width** | How much of the circle it covers. 90 is a quarter circle, 180 a half. |
| **Radius** and **Row spacing** | Distance from the bone, and the vertical gap between rows, for a 1.0 m eye height avatar. |
| **Face outward** | Turns each pocket to face away from the player, like a pouch on a belt. |
| **Keys** | **One key for all**: the pockets cycle on a single key. **One key per row**: each row cycles on its own key. **One key per pocket**: every pocket has its own key. |

The **Add Stow Point** button has the same sphere or upright box choice for a single pocket.
If you delete a layout object by hand, **Remove Empty Slots** in the same section clears the leftover blank slots.

### Adjusting a layout afterwards

Add Pocket Layout leaves the new `Pocket Layout` object selected. Its inspector
shows the same settings as above, and **changing any of them rebuilds the pockets
right away**: more pockets per row or more rows adds pockets (and their slots on
the stow manager), fewer removes them, and shape, size, angle, radius and spacing
re-place every pocket. Select the `Pocket Layout` object in the hierarchy at any
time to come back to it.

- Keys you set by hand are kept. They are only reassigned when you change the
  **Keys** mode, the pocket count or the rows.
- Moving a single pocket by hand is overwritten the next time you change a value on the layout.
- **Mirror** flips the layout to the other side (the centre angle changes sign).
- **Detach** keeps the pockets exactly as they are and removes the settings
  component, so you can move them freely afterwards.
- **Delete Layout** removes every pocket in the layout and their stow manager slots.

The settings component does nothing at runtime and is stripped from builds.

Everything is created under one `Pocket Layout` object on the bone, so you can
nudge or rotate the whole set afterwards and then fine-tune single pockets.
Undo removes the whole layout.

### Left-handed layouts

**Mirror Left / Right**, next to Add Stow Point in the manager's inspector,
flips every stow point across the player's centre line. A right-handed layout
becomes a left-handed one, and pressing it again flips it back. It moves each
point and mirrors its orientation, but it does not change the pose an item takes
inside the holster, so a holstered item may need its attachment rotation
adjusted. It can be undone with Ctrl+Z.

### Keys and groups

Desktop keys are the number keys 1 to 0. Slots that share a key form a **group**:
pressing the key shows the slot you last stowed into or cycled to, and pressing
it again within **Cycle Window Seconds** (default 1.2) steps to the next
occupied slot. That is how a bank of small slots, such as several grenade
pouches, fits on one key. When you stow with a key while holding an item, it goes
into the first free slot in that key's group that is big enough.

## Making an item stowable

**The quick way.** Right-click the item's `VRC Pickup` component and choose
**Make Stowable**. It adds `StowableManager` and `StowablePickup` and wires them
to each other.

The manager shows and hides the item as a whole, so the object it sits on **must
belong to that one pickup**, never a container that holds other items. The tool
warns about this and offers to use the pickup's current parent (only when that
parent holds nothing else) or to create a new parent for it. Inside a prefab
instance it refuses and asks you to unpack first, because it can't change the
parent there.

When it finishes, set **Stow Size** on the manager, and optionally **Stow Icon**
and **Stow Name** (see below).

**By hand.** On the pickup GameObject (the one with `VRC_Pickup`):

1. Add `StowablePickup`.
2. Add `StowableManager` to a **parent** of the pickup, never to the pickup
   object itself. The parent must stay active at all times; only the pickup
   child is ever disabled. See [[Script-Reference]] for why.
3. On the manager set:
   - **Stow Size**: which points will accept it.
   - **Pickup Visual Root**: the object hidden when the item is stowed and
     this client is not the owner. Usually the pickup object or its mesh root.
   - **Stowable Pickup**: leave empty to auto-find in children.
   - **Stow Icon** and **Stow Name**: optional, shown by HUDs that list stowed
     items. A pool or spawner can fill these in for you with `SetStowDisplay`.
   - **Event Targets** + the four event name fields: other `UdonSharpBehaviour`s
     that want `OnManagedPickup` / `OnManagedDrop` / `OnManagedStowed` /
     `OnManagedUnstowed`.

If the item is spawned from a pool or inventory, that system also has
obligations — see [[Script-Reference]].

### Letting VR players choose their handedness

The editor's Mirror tool changes the layout you author. To let each **VR player**
choose left- or right-handed at runtime, call the manager's mirror methods:

| Method | Use |
|---|---|
| `ToggleMirrored()`, `MirrorOn()`, `MirrorOff()` | No arguments, so a UI Button's On Click can call them. |
| `SetMirrored(bool)` | From your own Udon code. |
| `IsMirrored()` | Read the current state. |

Or use the ready-made **`StowMirrorToggle`** component: put it on an object with a
collider and Interact toggles the layout, or point a UI Toggle's On Value Changed
at its `OnToggleValueChanged`. Add the component to the manager's **Mirror Event
Targets** and it keeps itself in step with the layout, including the saved choice
restored when the player joins. It hides itself for desktop players.

Mirroring flips every stow point across the player's centre line, in the frame of
the bone it hangs from, and anything stowed follows. It has no effect for desktop
players, whose stow points are shown in front of the camera rather than on the
body.

**Saving the choice.** With **Persist Mirror** on (the default), the choice is
saved with VRChat Persistence as a PlayerData bool and restored on rejoin. The key
is **Mirror Player Data Key** (`UdonStow_MirrorLayout`, true means mirrored), so
any other system, such as a settings menu, can read it with
`PlayerData.TryGetBool(player, "UdonStow_MirrorLayout", out value)` without
asking the stow system.

## Desktop

Desktop players tap a mapped number key to bring a stow point in front of the
camera, then click to take the item out. This runs off `DesktopKeyPoller`, which
disables itself in VR by default.

- **Display Linger Seconds** (default 0.8) on the manager is how long a slot stays
  in front of the player after the key is released, so you can tap the key and
  then click, instead of holding the key. Set it to 0 to go back to hold-only.
- Holding an item and pressing a key stows it.
- `desktopDisplayDistance` controls how far in front the point is shown.
- Keys shared by several slots cycle through them; see
  [Keys and groups](#keys-and-groups).

## VR tracking

`playerTrackingParenting` follows the hip and torso bones. Some avatars rig the
chest backwards or the hips upside down, so it measures each bone against
player rotation once per avatar and stores a correction. It re-calibrates on
avatar change automatically — no action needed.

Assign `vrPlayerTrackingConnector` and `desktopKeyPollerObject` on the manager
so it can disable whichever half is not in use.
