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

1. Add a `PlayerStowSphere` under either the **Hips** or the **Chest** transform
   of the `StowSystem` prefab. Those are the only two bones the package ships
   tracking for — `playerTrackingParenting` follows the hip and chest bones, and
   a point parented anywhere else will not follow the player.

   A stow point is just a trigger volume, so technically it can live anywhere on
   the player; you would just have to write the tracking for that bone yourself.
   Out of the box, pick whichever of the two is closer to where the holster
   should sit — Hips for belt, thigh, and lower-back points, Chest for shoulder,
   sling, and upper-back points.
2. Position it where it should sit relative to the player. It is scaled by
   avatar eye height at runtime, so author it for a 1.0m-eye-height avatar.
3. Add it to `PlayerStowPointManager.stowPoints`. The custom inspector pairs
   each entry with a desktop number key in `stowKeys`.
4. On the `StowPoint`, set:
   - **Size Class** — the largest `StowSize` this point accepts. An item is
     rejected if its `StowableManager.stowSize` is larger.
   - **Only Accept Stowable Pickups** — reject any pickup with no
     `StowableManager`.
   - **Target Renderer / Default Material / Active Material** — the highlight
     that appears when a valid item is near.

## Making an item stowable

On the pickup GameObject (the one with `VRC_Pickup`):

1. Add `StowablePickup`.
2. Add `StowableManager` to a **parent** of the pickup, never to the pickup
   object itself. The parent must stay active at all times; only the pickup
   child is ever disabled. See [[Script-Reference]] for why.
3. On the manager set:
   - **Stow Size** — which points will accept it.
   - **Pickup Visual Root** — the object hidden when the item is stowed and
     this client is not the owner. Usually the pickup object or its mesh root.
   - **Stowable Pickup** — leave empty to auto-find in children.
   - **Event Targets** + the four event name fields — other `UdonSharpBehaviour`s
     that want `OnManagedPickup` / `OnManagedDrop` / `OnManagedStowed` /
     `OnManagedUnstowed`.

If the item is spawned from a pool or inventory, that system also has
obligations — see [[Script-Reference]].

## Desktop

Desktop players hold a mapped number key to bring a stow point in front of the
camera, then release to stow or retrieve. This runs off `DesktopKeyPoller`,
which disables itself in VR by default, and `desktopDisplayDistance` on the
manager controls how far in front the point is shown.

## VR tracking

`playerTrackingParenting` follows the hip and torso bones. Some avatars rig the
chest backwards or the hips upside down, so it measures each bone against
player rotation once per avatar and stores a correction. It re-calibrates on
avatar change automatically — no action needed.

Assign `vrPlayerTrackingConnector` and `desktopKeyPollerObject` on the manager
so it can disable whichever half is not in use.
