# Script reference

| Script | Sync | Role |
|---|---|---|
| `StowableManager` | Manual | Per-item state owner. Holds the synced stow bool, derives pickup visibility and pickupability, relays events. |
| `StowablePickup` | None | Sits on the pickup GameObject. Relays `OnPickup`/`OnDrop` to the manager, toggles `VRC_Pickup.pickupable`. |
| `StowPoint` | None | One holster. Detects a held pickup entering, checks size class, locks it. |
| `StowPointAttachmentPoint` | None | Per-frame loop pinning a locked pickup to its point. |
| `PlayerStowPointManager` | None | Owns a player's set of points; desktop key handling and the in-front display. |
| `playerTrackingParenting` | None | Follows player bones so points sit on the body. |
| `DesktopKeyPoller` | None | Number-key input for desktop; disables itself in VR. |

**Only `StowableManager` syncs.** Everything on the stow-point side is local to
the player wearing it. That single fact drives most of what follows.

## Hierarchy

`StowableManager` must sit on a **parent** of the pickup, not on the pickup
GameObject itself:

```
ItemRoot            <- StowableManager (always active, never disabled)
  Pickup            <- VRC_Pickup + StowablePickup + Rigidbody (toggled)
```

With the [Udon Combat System](https://github.com/Toly65/UdonCombatSystem/wiki)
this is already the out-of-the-box layout: the gun script and `StowableManager`
sit together on the always-active root, and the gun's pickup is the child that
gets toggled.

```
GunRoot             <- UCS_ComplexGun + StowableManager   (always active)
  Pickup            <- VRC_Pickup + StowablePickup        (toggled)
```

The manager is the only synced behaviour here, and a disabled GameObject
receives no network events in Udon. If the manager lived on the pickup, then
disabling the pickup to despawn the item would also stop the manager from
deserializing — remote clients would freeze on whatever stow state they last
saw, and the item could never sync its way back.

So: the root stays active for the whole session; only the pickup child is turned
on and off.

## The three states

Easy to confuse, so this is the authoritative definition:

| Flag | Where | Scope | Question it answers |
|---|---|---|---|
| `itemSpawned` | `StowableManager`, private — `SetItemSpawned` / `IsItemSpawned` | Local, mirrored by the owning system's own sync | **Does this item exist in the world right now?** |
| `IsStowedSynced` | `StowableManager`, `[UdonSynced]` | Networked | **Is this item in someone's stow point?** |
| `pickupable` | `VRC_Pickup`, via `StowablePickup.SetPickupable` | Local, derived | **Is this client allowed to grab it?** |

They are not interchangeable:

- `itemSpawned` is the outermost gate. When false everything else is ignored and
  the pickup is forced off. Only an owning system — a pool, spawner, or
  inventory — sets it. The stow system never does.
- `IsStowedSynced` is the only networked piece. It survives ownership changes
  and reaches late joiners.
- `pickupable` is never authored directly. It is derived on every change.

### The derivation

`StowableManager.ApplyPickupState()` is the single place all three meet:

```
if (!itemSpawned)                     -> visuals off, pickupable off.  Stop.
shouldBeVisible = !IsStowedSynced || Networking.IsOwner(gameObject)
                                      -> visuals and pickupable both follow this.
```

The second line is what stops theft: while an item is stowed, only its owner can
see or grab it. Remote players get `pickupable = false`, so they cannot pull it
out of someone else's holster.

It runs from `Start`, `OnDeserialization`, `OnOwnershipTransferred`,
`SetItemSpawned`, and every stow state change, so no caller has to remember to
refresh anything.

## Stow points are local-only

`StowPoint`, `StowPointAttachmentPoint`, `PlayerStowPointManager` and
`playerTrackingParenting` are all `BehaviourSyncMode.None`, and a point only
ever accepts a pickup returned by `localplayer.GetPickupInHand(...)`.
Consequences:

- No player can stow another player's item, and none can unstow one either.
- Each client only knows about the items stowed in *its own* points.
- A despawn performed on one client therefore cannot clean up stow locks held on
  other clients. Something has to tell them.

## Integrating a pool, spawner, or inventory

On despawn / return-to-pool, in this order:

```csharp
stowableManager.ForceUnstowEverywhere();  // every client releases its own stow point
stowableManager.SetItemSpawned(false);    // gate the pickup off
// ...then your own despawn (disable, reposition, sync)
```

On respawn:

```csharp
stowableManager.ResetStowedState();       // clear stale synced stow state
stowableManager.SetItemSpawned(true);
```

Call `SetItemSpawned(false)` from your `Awake`, before `StowableManager.Start`
runs, so a pooled item never flashes visible for a frame.

Your spawner must also keep the **manager's root object active at all times**
and toggle only the pickup child (see [Hierarchy](#hierarchy)). A spawner that
disables the whole item root to despawn it will break sync for that item.

### Don't track pool state from the pickup's active state

Object pools commonly ask "is this entry's GameObject active?" to decide what is
in the pool and what is out. **That is unreliable here.** The stow system turns
the pickup off for reasons that have nothing to do with pooling:

- a stowed item is hidden on every client that does not own it;
- the desktop stow flow hides the pickup while it is held in front of the camera.

An out-of-pool item can therefore be inactive on most clients, and a pool that
reads `activeSelf` will hand the same item out twice.

Track pool membership in your own synced state on the manager's root object
instead — usually an extra `[UdonSynced]` bool on the component that owns the
item, set explicitly on spawn and despawn, and mirrored in `OnDeserialization`.
`StowableManager.IsItemSpawned()` reflects what *you* last told it, so it is
safe to read, but it is local-only and is not a substitute for syncing your own
pool state to late joiners.

`ResetStowedState()` deliberately does **not** call `RequestSerialization` —
spawners usually batch it into one sync of their own. If yours does not, call
`RequestSerialization` yourself.

### Worked example

A minimal pool that gets all of this right. Two scripts: one on each pooled
item's root, one on the pool itself.

```csharp
// StowablePoolItem.cs
// Lives on the ITEM ROOT, alongside StowableManager. This object stays active
// for the whole session; only the pickup child is toggled.
using UdonSharp;
using UnityEngine;
using VRC.SDKBase;

[UdonBehaviourSyncMode(BehaviourSyncMode.Manual)]
public class StowablePoolItem : UdonSharpBehaviour
{
    [SerializeField] private StowableManager stowableManager;
    [SerializeField] private GameObject pickupRoot;   // the VRC_Pickup child

    // The authority on pool membership. Never read pickupRoot.activeSelf for this.
    [UdonSynced] private bool syncedInUse;

    private void Awake()
    {
        // Before StowableManager.Start, so a pooled item never flashes visible.
        if (stowableManager != null) stowableManager.SetItemSpawned(false);
    }

    public bool IsInUse() { return syncedInUse; }

    public void Spawn(VRCPlayerApi owner, Vector3 position, Quaternion rotation)
    {
        Networking.SetOwner(owner, gameObject);
        // The pickup child usually has its own VRCObjectSync, so it needs
        // ownership transferred independently of the root.
        if (pickupRoot != null) Networking.SetOwner(owner, pickupRoot);

        syncedInUse = true;
        stowableManager.ResetStowedState();   // drop stale stow state from the last life
        ApplyState(true);
        pickupRoot.transform.SetPositionAndRotation(position, rotation);

        RequestSerialization();               // one sync for all of the above
    }

    public void Despawn()
    {
        if (!Networking.IsOwner(gameObject))
            Networking.SetOwner(Networking.LocalPlayer, gameObject);

        // Tell every client's stow point to let go BEFORE hiding anything,
        // or a remote holster drags the item straight back next frame.
        stowableManager.ForceUnstowEverywhere();

        syncedInUse = false;
        ApplyState(false);

        RequestSerialization();
    }

    public override void OnDeserialization()
    {
        ApplyState(syncedInUse);
    }

    // Local application of the synced state. Runs on every client.
    private void ApplyState(bool inUse)
    {
        stowableManager.SetItemSpawned(inUse);

        if (pickupRoot == null) return;

        VRC_Pickup pickup = (VRC_Pickup)pickupRoot.GetComponent(typeof(VRC_Pickup));
        if (!inUse && pickup != null && pickup.IsHeld) pickup.Drop();

        // StowableManager governs its own pickupVisualRoot, which may be a
        // different object than the pickup - toggle the pickup explicitly too.
        if (pickupRoot.activeSelf != inUse) pickupRoot.SetActive(inUse);

        if (!inUse)
        {
            Rigidbody rb = (Rigidbody)pickupRoot.GetComponent(typeof(Rigidbody));
            if (rb != null) { rb.velocity = Vector3.zero; rb.angularVelocity = Vector3.zero; }
        }
    }
}
```

```csharp
// StowablePool.cs
// The pool itself. Picks a free entry by asking the item, never by asking Unity
// whether its GameObject is active.
using UdonSharp;
using UnityEngine;
using VRC.SDKBase;

[UdonBehaviourSyncMode(BehaviourSyncMode.None)]
public class StowablePool : UdonSharpBehaviour
{
    [SerializeField] private StowablePoolItem[] items;
    [SerializeField] private Transform spawnPoint;

    public StowablePoolItem Acquire()
    {
        for (int i = 0; i < items.Length; i++)
        {
            StowablePoolItem item = items[i];
            if (item != null && !item.IsInUse())
            {
                item.Spawn(Networking.LocalPlayer, spawnPoint.position, spawnPoint.rotation);
                return item;
            }
        }
        return null;   // pool exhausted - size it for your worst case
    }

    public void ReturnAll()
    {
        for (int i = 0; i < items.Length; i++)
        {
            if (items[i] != null && items[i].IsInUse()) items[i].Despawn();
        }
    }
}
```

The four things that make it correct, in order of how often they get missed:

1. `syncedInUse` on the root, not `activeSelf` on the pickup.
2. `ForceUnstowEverywhere()` before the item is hidden.
3. The root is never disabled, so `OnDeserialization` still arrives.
4. Ownership of the pickup child is transferred separately from the root.
   `Networking.SetOwner` does **not** propagate to children, and if the pickup has
   its own `VRCObjectSync` the old owner's transform sync will snap it back to
   the pool position instead of leaving it at the spawn point.

### Generating the pool from the editor

Nobody wants to drag 40 children into an array by hand. A small custom inspector
can duplicate a prefab into the pool and fill the `items` array for you.

Two things it must get right, both specific to this system:

- The duplicated **root stays active** and only the pickup child is disabled, so
  the pooled item matches the runtime contract from the moment it is created.
- The array is written through `SerializedObject`, so a `[SerializeField]
  private` field can be filled without making it public.

```csharp
// StowablePoolEditor.cs  -  put this in an Editor folder, or guard it as shown.
#if UNITY_EDITOR
using UnityEngine;
using UnityEditor;

[CustomEditor(typeof(StowablePool))]
public class StowablePoolEditor : Editor
{
    private GameObject itemPrefab;
    private int count = 20;

    public override void OnInspectorGUI()
    {
        DrawDefaultInspector();

        GUILayout.Space(8);
        itemPrefab = (GameObject)EditorGUILayout.ObjectField("Item Prefab", itemPrefab, typeof(GameObject), false);
        count = Mathf.Max(1, EditorGUILayout.IntField("Count", count));

        if (GUILayout.Button($"Generate Pool ({count})"))
        {
            GeneratePool((StowablePool)target, itemPrefab, count);
        }

        if (GUILayout.Button("Rebuild Item List"))
        {
            BakeItems((StowablePool)target);
        }
    }

    private static void GeneratePool(StowablePool pool, GameObject prefab, int count)
    {
        if (pool == null || prefab == null)
        {
            EditorUtility.DisplayDialog("Generate Pool", "Assign an item prefab first.", "OK");
            return;
        }

        GameObject root = pool.gameObject;
        Undo.SetCurrentGroupName("Generate Stowable Pool");
        Undo.RegisterFullObjectHierarchyUndo(root, "Generate Stowable Pool");

        for (int i = 0; i < count; i++)
        {
            // InstantiatePrefab keeps the prefab link so later prefab edits propagate.
            GameObject instance = PrefabUtility.InstantiatePrefab(prefab) as GameObject;
            if (instance == null) instance = Object.Instantiate(prefab);
            Undo.RegisterCreatedObjectUndo(instance, "Generate Stowable Pool");

            instance.name = $"{prefab.name}_pooled_{i + 1}";
            instance.transform.SetParent(root.transform, false);

            // The contract: root active for networking, pickup child off until spawned.
            instance.SetActive(true);
            if (instance.transform.childCount > 0)
            {
                instance.transform.GetChild(0).gameObject.SetActive(false);
            }
        }

        BakeItems(pool);
    }

    // Fills the private [SerializeField] StowablePoolItem[] items array.
    private static void BakeItems(StowablePool pool)
    {
        StowablePoolItem[] found = pool.GetComponentsInChildren<StowablePoolItem>(true);

        SerializedObject so = new SerializedObject(pool);
        SerializedProperty prop = so.FindProperty("items");
        prop.arraySize = found.Length;
        for (int i = 0; i < found.Length; i++)
        {
            prop.GetArrayElementAtIndex(i).objectReferenceValue = found[i];
        }
        so.ApplyModifiedProperties();

        EditorUtility.SetDirty(pool);
    }
}
#endif
```

`GetComponentsInChildren<T>(true)` needs that `true`: pooled items sit on active
roots, but if anything in the chain is disabled at author time the default
search skips it and you get a short array with no error.

Baking the array in the editor also means the pool never has to scan its
children at runtime. `Start` on a large pool otherwise walks the whole hierarchy
on every client, on a platform where that is expensive.

> Put the editor class in an `Editor` folder or inside `#if UNITY_EDITOR`, and
> keep it in a separate file from the `UdonSharpBehaviour`. UdonSharp compiles
> the runtime class, and editor-only types in the same file will break that
> build.

### Batch the spawn into one serialization

A spawn changes several synced fields at once — in use, pickup active, whatever
payload the item carries. Set them all first and call `RequestSerialization`
**once** at the end, as `Spawn` above does. Three setters that each serialize
produce three round trips and a window where remote clients see a half-spawned
item — usually visible as an item that appears at the pool position for a frame
before it jumps to the spawn point.

`ResetStowedState()` exists for exactly this: it clears the stow flag *without*
serializing, so it can be folded into the spawn's single sync. Call it before
that `RequestSerialization`, or a stale `_isStowedSynced = true` from the item's
previous life gets bundled into the spawn and hides the item on every remote.

### How ForceUnstowEverywhere works

`StowPoint` registers itself on the manager (`RegisterStowPoint`) when it locks
an item, and deregisters on release. `ForceUnstowEverywhere()` sends a network
event to All; each client's `ForceUnstowLocal()` releases whatever *its* point
was holding. Only the owner touches the synced stow bool, so a mass despawn does
not start an ownership fight between clients.

### The backstop

If a despawn system forgets the call, `StowPoint.ReleaseIfPickupDespawned()`
catches it: the attachment loop checks each frame whether the pickup went
inactive **and** `IsItemSpawned()` is false, and releases if so. Without any
release the loop keeps writing the dead pickup's transform to the stow point
every frame, so it snaps back to the holster instead of the spawn point when it
respawns.

This is a safety net, not the contract. Prefer the explicit call — it also
covers despawns that never deactivate the GameObject.

> **Despawned is not the same as hidden.** An inactive pickup GameObject is not
> proof the item despawned; a stowed item is deliberately hidden on non-owner
> clients. That is why the backstop checks `IsItemSpawned()` rather than trusting
> `activeInHierarchy` alone. Getting this wrong drops a still-stowed item out of
> a player's holster.

## Item display data and HUD getters

Systems that draw a list of stowed items, such as the Udon Combat System's stow
hotbar, read these. None of them sync.

| Member | Notes |
|---|---|
| `StowableManager.GetStowIcon()` / `GetStowName()` | The item's **Stow Icon** and **Stow Name** fields. |
| `StowableManager.SetStowDisplay(name, icon)` | For owning systems such as pools. Only fills a field the item has not set itself, so a per-item icon wins. The Combat System's `BulkPreOrderPool` calls this at start with its Item Name and Item Icon. |
| `StowPoint.GetStowedPickup()` | The pickup stowed here, or null. Still valid while a desktop stow has the pickup object hidden. |
| `StowPoint.GetStowedManager()` | The `StowableManager` of the stowed item, or null. |
| `PlayerStowPointManager.GetStowPointCount()` / `GetStowPoint(index)` | The slots, in the order of `stowPoints`. |
| `PlayerStowPointManager.GetActiveStow()` | The slot currently shown in front of the desktop player, or -1. |

## Relayed events

`StowableManager` forwards four events to every behaviour in `eventTargets`,
with names configurable in the inspector:

| Default name | Fired when |
|---|---|
| `OnManagedPickup` | The item is picked up (also forces it unstowed). |
| `OnManagedDrop` | The item is dropped. |
| `OnManagedStowed` | The item locks into a stow point. |
| `OnManagedUnstowed` | The item leaves a stow point. |
