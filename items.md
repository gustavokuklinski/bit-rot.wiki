# Item System Documentation

This document explains the structure and attributes used in the game's item XML files. All items follow a basic root structure, but their behavior changes based on the `type` attribute.

## 1. Root Attributes
Every item starts with an `<item>` tag.

| Attribute | Type | Description |
| :--- | :--- | :--- |
| `name` | String | The unique identification name of the item. |
| `type` | String | Determines the item category (e.g., `weapon_ranged`, `consumable_food`, `container`). |
| `allow_belt` | Boolean | If `true`, the item can be placed in the character's quick-access belt. |
| `consume_time` | Float | (Only for consumables) Time in seconds it takes to use the item. |
| `liquid` | Boolean | (Only for liquids) Defines if the item is a liquid unit. |
| `state` | String | (Only for utilities) Defines the state of the item (e.g., `on` or `off`). |
| `disposable` | Boolean | (Only for containers) If `true`, the container is destroyed when empty. |
| `tip` | String | The tooltip text shown to the player when hovering over the item. |

---

## 2. The `<properties>` Block
The properties block defines the physical and functional characteristics of the item.

### Common Properties
| Property | Attribute | Description |
| :--- | :--- | :--- |
| `<weight>` | `weight` | The weight of a single unit of the item. |
| `<capacity>` | `value` | The maximum amount of this item that can be stacked in one slot. |
| `<load>` | `min`/`max` or `value` | The amount of the item found when spawning or the current amount. |
| `<sprite>` | `file` | The filename of the image used for the item icon. |

### Type-Specific Properties

#### A. Weapons (`weapon_ranged`, `weapon_melee`, `weapon_throw`)
*   **Durability:** `<durability min="X" max="Y" />` — The health of the weapon.
*   **Damage:** `<damage min="X" max="Y" />` — Damage dealt per hit.
*   **Knockback:** `<knockback value="X" />` — How far the target is pushed back.
*   **Ammo:** `<ammo type="Item Name" />` — The specific ammo item required.
*   **Firing (Ranged Only):** `<firing pellets="X" spread_angle="Y" distance="Z" machine_gun="bool" firing_second="F" />`
    *   `pellets`: Number of projectiles per shot (e.g., 6 for shotguns).
    *   `spread_angle`: The cone of fire.
    *   `distance`: Max effective range.
    *   `machine_gun`: If true, the weapon fires continuously.
    *   `firing_second`: Delay between shots.
*   **Explosion (Throwables Only):** `<explosion value="X" />` — The radius of the blast.
*   **Skill:** `<skill type="range/melee" />` — Which skill is used/improved by this weapon.

#### B. Consumables (`food`, `medication`, `drugs`, `liquid`, `book`)
*   **Restore/Reduce:** `<restore status="[status]" value="X" />` or `<reduce status="[status]" value="X" />`
    *   Modifies player stats like `[health]`, `[food]`, `[water]`, `[anxiety]`, `[infection]`, or `[stamina]`.

#### C. Containers (`container`)
*   **Allow Liquid:** `allow_liquid="true"` — Whether the container can hold liquid units.
*   **Weight Reduction:** `<weight reduction="X%" />` — Percentage of contents' weight ignored when inside.

#### D. Utilities (`utility`)
*   **Light:** `<light min="X" max="Y" />` — Light radius emitted by the item.
*   **Fuel:** `<fuel type="[Item1, Item2]" />` — Items that can be used to refuel the utility.
*   **Require:** `<require type="[Item]" />` — Item needed to activate the utility (e.g., Matches to start a fire).

---

## 3. Special Tags

### `<loot>` (Containers Only)
Defines what items are inside a container when it spawns.
*   `name`: The item to spawn.
*   `chance`: Probability (0.0 to 1.0) of the item appearing.

### `<sound>` (Weapons/Utilities)
Defines audio files for actions.
*   `<shoot src="file.ogg" />`, `<reload src="file.ogg" />`, `<explosion src="file.ogg" />`.

### `<text>` (Text items)
Contains the literal string of text the player reads when opening a document.

### `<spawn>`
*   `chance`: Probability of the item appearing in the world.
*   `spawn_amount_global`: (Quest items) Total number of these items existing in the entire map.
*   `spawn_maptile`: Which map tile the item spawns on.