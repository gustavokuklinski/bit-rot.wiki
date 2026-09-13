# Crafting System Documentation

This document explains the logic and attributes of the recipe XML files. Crafting is divided into three main types: `create`, `repair`, and `dismantle`.

## 1. Root Recipe Attributes
All recipes are contained within a `<recipe>` tag.

| Attribute | Type | Description |
| :--- | :--- | :--- |
| `type` | String | The type of the output item (e.g., `weapon_melee`, `resource`). |
| `craft` | String | The action type: `create`, `repair`, or `dismantle`. |
| `output` | String | The name of the item produced by the recipe. |
| `amount` | Integer | The quantity of the output item produced. |
| `time` | Float | Time in seconds required to complete the craft. |
| `gain_xp` | List | XP gained upon completion. Format: `[skill:value, skill:value]`. |
| `magazine` | String | (Optional) The recipe book/magazine required to unlock this craft. |
| `req_level` | List | (Optional) Minimum skill levels required to perform the craft. |

---

## 2. Ingredient Logic (`<ingredient>`)
Ingredients are the items consumed or required to perform the craft.

| Attribute | Type | Description |
| :--- | :--- | :--- |
| `name` | String | The name of the required item. Can be a single name or a list in brackets `[Item A, Item B]` (any one will work). |
| `amount` | Integer | The quantity of the item required. |
| `destroy` | Boolean | If `true`, the item is consumed. If `false`, the item is a tool (e.g., Hammer) and remains in inventory. |

---

## 3. Result Logic (`<result>`)
Used primarily in `dismantle` recipes to define what is recovered.

| Attribute | Type | Description |
| :--- | :--- | :--- |
| `name` | String | The item recovered. |
| `amount` | Integer | The quantity recovered. |
| `chance` | Float | Probability (0.0 to 1.0) of recovering this specific item. |

---

## 4. Crafting Types Explained

### A. Create (`craft="create"`)
The standard process of turning raw materials into a new item.
*   **Example:** `Stone` + `Stick` $\rightarrow$ `Primitive Hammer`.
*   Requires specific ingredients and sometimes a `magazine` for the knowledge.

### B. Repair (`craft="repair"`)
Restores the durability of a damaged item.
*   **Requirement:** The damaged item must be listed as an ingredient with `destroy="false"`.
*   **Example:** `Damaged Axe` + `Duck Tape` + `Blueprint` $\rightarrow$ `Repaired Axe`.

### C. Dismantle (`craft="dismantle"`)
Breaks an item down into its base components.
*   **Requirement:** Usually requires a tool (e.g., `Screwdriver` or `Wrench`) with `destroy="false"`.
*   **Outcome:** Uses the `<result>` tag instead of an `output` attribute to provide random drops.
*   **Example:** `9mm Ammo` $\rightarrow$ `Powder` (50% chance), `9mm Capsule` (80% chance).