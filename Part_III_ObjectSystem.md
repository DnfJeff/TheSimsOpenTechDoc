# Part III: Object System

> **How objects are defined, behave, and interact in The Sims**

This part covers everything that makes objects work: definitions, behaviors, interactions, routing, and the virtual machine that executes it all.

---

## Document Navigation

| Part                                            | Focus                        | Status          |
| ----------------------------------------------- | ---------------------------- | --------------- |
| [I. Foundations](Part_I_Foundations.md)         | Architecture & Concepts      |                 |
| [II. Containers](Part_II_Containers.md)         | FAR & IFF Formats            |                 |
| **III. Object System**                          | OBJD, BHAV, VM               | 📍 You are here |
| [IV. Graphics & Animation](Part_IV_Graphics.md) | Sprites, Meshes, Animation   |                 |
| [V. Game Content](Part_V_GameContent.md)        | Characters, Careers, Strings |                 |
| [VI. Tools & Workflows](Part_VI_Tools.md)       | IFFSnooper Guides            |                 |

---

## Key Terms

| Term          | Definition                                                     |
| ------------- | -------------------------------------------------------------- |
| **OBJD**      | Object Definition — master resource defining object properties |
| **OBJf**      | Object Functions — entry point table for behaviors             |
| **BHAV**      | Behavior — VM subroutine containing executable code            |
| **BCON**      | Behavioral Constants — tunable integer values                  |
| **TTAB**      | Tree Table — interaction definitions (pie menu)                |
| **GLOB**      | Global — reference to shared semi-global file                  |
| **SLOT**      | Slot — routing positions for Sims and container positions for held objects |
| **Opcode**    | Instruction code specifying VM operation                       |
| **Primitive** | Built-in VM operation (opcodes below 256; 0–51 implemented)    |

---

## Chapter 1: OBJD Object Definition

### Overview

OBJD is the master resource defining an object — 108 two-byte fields (105 in use) control identity, appearance, behavior, pricing, and categorization.

| Property   | Value                           |
| ---------- | ------------------------------- |
| Type code  | `OBJD`                          |
| Version    | 138 (documented)                |
| Size       | 216 bytes (108 × 2-byte fields) |
| Byte order | Little-endian                   |

💡 A few early system objects (cursors, the Sim skeleton) still carry version 136 OBJDs of 160 bytes (80 fields). Readers should accept shorter chunks and treat missing fields as 0.

### Object Roles

| Configuration       | master_id | sub_index     | Usage                |
| ------------------- | --------- | ------------- | -------------------- |
| Single-tile         | `0`       | ignored       | Most objects         |
| Master (multi-tile) | non-zero  | `0xFFFF` (-1) | Object-wide settings |
| Slave (multi-tile)  | non-zero  | `(y<<8)\|x`   | Per-tile settings    |

⚠️ **Multi-tile objects:** Each tile needs its own OBJD and its own GUID, plus one extra master OBJD (sub_index `-1`) that is not a tile. The master holds the catalog data (price, catalog strings, categories, depreciation); the engine finds it by `master_id` + sub_index `-1`. A tile whose tree_table_id is `-1` uses the master's tree table. Tiles hold their own graphics and position.

### Key Field Groups

#### Header and Graphics (Offsets 0-4)

| Offset | Field              | Description                  |
| ------ | ------------------ | ---------------------------- |
| 0-1    | version            | Format version (138)         |
| 2      | initial_stack_size | Stack allocation (4 typical) |
| 3      | base_graphic       | First DGRP resource ID       |
| 4      | num_graphics       | DGRP count for object states |

#### GUID (Offsets 14-15)

| Offset | Field | Description                       |
| ------ | ----- | --------------------------------- |
| 14-15  | guid  | 32-bit globally unique identifier |

⚠️ **GUID Uniqueness:** Every OBJD (including each tile of a multi-tile object) must have a GUID that is unique across all installed content; Maxis never reuses one. Duplicates make one of the objects unreachable.

#### Object Type (Offset 9)

| Code | Type     | Description                                                         |
| ---- | -------- | ------------------------------------------------------------------- |
| 2    | person   | Sims and NPCs                                                       |
| 4    | normal   | Most objects (including tiles and hidden helpers)                   |
| 7    | sim_type | Controllers and generators (also a few stoves); distance to it is 0 |
| 8    | portal   | Doors, windows, stairs                                              |
| 9    | cursor   | Tile and wall cursors                                               |
| 10   | —        | Skill tokens (Unleashed, Vacation)                                  |
| 11   | internal | Destination markers, scheduler                                      |
| 12   | —        | Inventory items (gifts, pet collars, magazines, seeds…)             |
| 13   | —        | Hotel key token                                                     |
| 34   | —        | Pizza boxes only                                                    |

Names come from `Behavior.iff` STR# 246 ("—" = not named there). Code 0 ("unknown") is named but no Maxis object uses it.

#### Pricing (Offsets 18, 34-38)

| Offset | Field                | Description                |
| ------ | -------------------- | -------------------------- |
| 18     | price                | Purchase price (Simoleans) |
| 34     | sale_price           | Static value; not used by the depreciation code (purpose unconfirmed) |
| 35     | initial_depreciation | First loss: subtracted while the value still equals the price |
| 36     | daily_depreciation   | Loss per depreciation step after that |
| 37     | self_depreciating    | Non-zero: the engine skips depreciation (the object handles it) |
| 38     | depreciation_limit   | Minimum resale floor       |

💡 The current value is stored per object, not in the OBJD. For multi-tile objects the engine uses the master OBJD's pricing fields.

#### Catalog Categories (Offsets 39-40)

**Room Sort Flags (Offset 39):**

| Mask | Category      |
| ---- | ------------- |
| 0x01 | Kitchen       |
| 0x02 | Bedroom       |
| 0x04 | Bathroom      |
| 0x08 | Family room   |
| 0x10 | Outside       |
| 0x20 | Dining room   |
| 0x40 | Miscellaneous |
| 0x80 | Study         |

**Function Sort Flags (Offset 40):**

| Mask | Category    |
| ---- | ----------- |
| 0x01 | Seating     |
| 0x02 | Surfaces    |
| 0x04 | Appliances  |
| 0x08 | Electronics |
| 0x10 | Plumbing    |
| 0x20 | Decorative  |
| 0x40 | General     |
| 0x80 | Lighting    |

#### Motive Ratings (Offsets 82-88)

These values appear in the object's catalog description:

| Offset | Rating  |
| ------ | ------- |
| 82     | Hunger  |
| 83     | Comfort |
| 84     | Hygiene |
| 85     | Bladder |
| 86     | Energy  |
| 87     | Fun     |
| 88     | Room    |

#### Skill Flags (Offset 89)

| Mask | Skill      |
| ---- | ---------- |
| 0x01 | Cooking    |
| 0x02 | Mechanical |
| 0x04 | Logic      |
| 0x08 | Body       |
| 0x10 | Creativity |
| 0x20 | Charisma   |
| 0x40 | Study      |

#### Build Mode Types (Offset 69)

| Code | Tool                                  |
| ---- | ------------------------------------- |
| 0    | None (Buy mode object)                |
| 1    | Door                                  |
| 2    | Window                                |
| 3    | Stair                                 |
| 4    | Plant                                 |
| 5    | Fireplace                             |
| 6    | Column (also arches and fence pieces) |
| 7    | Pool equipment                        |

Names follow `Behavior.iff` STR# 234. Most multi-tile pieces that aren't the master (nearly all door, window and stair tiles) use `0xFFFF`.

#### Expansion Sort Fields

| Offset | Field            | Expansion    |
| ------ | ---------------- | ------------ |
| 94     | function_subsort | Hot Date (sub-sort inside function sort) |
| 95     | downtown_sort    | Hot Date     |
| 97     | vacation_sort    | Vacation     |
| 99     | community_sort   | Unleashed    |
| 103    | studiotown_sort  | Superstar    |
| 104    | magictown_sort   | Makin' Magic (not labeled in STR# 204) |

### Complete Field Index

From Behavior.iff STR# 204:

| Index | Name                                  | Index   | Name                                          |
| ----- | ------------------------------------- | ------- | --------------------------------------------- |
| 0-1   | version_1/2                           | 51      | motive_effects_id                             |
| 2     | initial_stack_size                    | 52-53   | old tree id (cleanup, level info request)     |
| 3-4   | base_graphic/num                      | 54      | catalog_popup_id                              |
| 5-6   | old tree id (main, gardening)         | 55      | old tree id (serving surface)                 |
| 7     | tree_table_id                         | 56-57   | level_offset, shadow                          |
| 8     | interaction_group                     | 58      | num_attributes                                |
| 9     | type                                  | 59-60   | old tree id (clean, queue skipped)            |
| 10-11 | master_id/sub_index                   | 61      | front_direction                               |
| 12    | old tree id (wash hands)              | 62      | old tree id (wall adjacency changed)          |
| 13    | anim_table_id                         | 63      | mt_lead_object                                |
| 14-15 | guid_1/2                              | 64-65   | dynamic_sprites                               |
| 16    | disabled                              | 66-67   | chair_entry_flags, tile_width                 |
| 17    | old tree id (portal)                  | 68      | inhibit_suit_copying                          |
| 18    | price                                 | 69      | build_mode_type                               |
| 19    | body_strings_id                       | 70-73   | original/suit_guid                            |
| 20    | slots_id                              | 74      | old tree id (pickup)                          |
| 21    | old tree id (allow intersection)      | 75      | thumbnail_graphic                             |
| 22-23 | unused (see note)                     | 76-77   | shadow_flags, footprint_mask                  |
| 24-33 | old tree id (prepare food … stand)    | 78      | old tree id (dynamic multi-tile update)       |
| 34-38 | depreciation fields                   | 79      | shadow_brightness                             |
| 39-40 | room/function_sort                    | 80      | old tree id (repair)                          |
| 41    | catalog_strings_id                    | 81      | wall_style_sprite_id                          |
| 42    | is_global_sim_object                  | 82-88   | motive ratings                                |
| 43-45 | old tree id (init, place, user pickup)| 89      | rating_skill_flags                            |
| 46    | wall_style                            | 90-93   | num_type_attributes, misc_flags, type_attr_guid |
| 47-48 | old tree id (load, user place)        | 94-96   | function_subsort, downtown_sort, keep_buying  |
| 49    | object_version                        | 97-99   | vacation_sort, reset_lot_action, community_sort |
| 50    | old tree id (room changed)            | 100-104 | dream/render/vitaboy flags, studiotown_sort, (magictown_sort) |

💡 STR# 204 calls 22–23 "unused", but Maxis files use them: field 22 is 1 in 3,809 OBJDs (FreeSO calls it `UsesFnTable`; the engine ignores it when it picks the entry table, see Chapter 2), and field 23 is 202 in 240 OBJDs. Field 104 has no label in STR# 204; the engine uses it as a catalog sort like 103.

---

## Chapter 2: OBJf Object Functions

### OBJf Overview

OBJf provides a vtable-like entry point table for object behaviors, replacing deprecated OBJD "old tree ID" fields.

| Property      | Value          |
| ------------- | -------------- |
| Type code     | `OBJf`         |
| Typical count | 31 entry pairs |

### Structure

**Header (16 bytes):**

| Offset | Size | Field       | Value                  |
| ------ | ---- | ----------- | ---------------------- |
| 0      | 4    | Reserved    | 0                      |
| 4      | 4    | Version     | 0                      |
| 8      | 4    | Identifier  | `fJBO` (little-endian) |
| 12     | 4    | Entry count | Number of pairs        |

**Entry Pairs (4 bytes each):**

| Offset | Size | Field          |
| ------ | ---- | -------------- |
| 0      | 2    | Guard BHAV ID  |
| 2      | 2    | Action BHAV ID |

### Guard vs Action Functions

| Function   | Purpose                   | Returns    |
| ---------- | ------------------------- | ---------- |
| **Guard**  | Check if action available | True/False |
| **Action** | Execute the interaction   | (executes) |

### Entry Point Index

| Index | Entry                    | Index | Entry            |
| ----- | ------------------------ | ----- | ---------------- |
| 0     | init                     | 16    | gardening        |
| 1     | main                     | 17    | wash_hands       |
| 2     | load                     | 18    | prep             |
| 3     | cleanup                  | 19    | cook             |
| 4     | queue_skipped            | 20    | surface          |
| 5     | allow_intersection       | 21    | dispose          |
| 6     | wall_adjacency_changed   | 22    | food             |
| 7     | room_changed             | 23    | pickup_from_slot |
| 8     | dynamic_multitile_update | 24    | wash_dish        |
| 9     | placement                | 25    | eating_surface   |
| 10    | pick_up                  | 26    | sit              |
| 11    | user_placement           | 27    | stand            |
| 12    | user_pickup              | 28    | clean            |
| 13    | level_info_request       | 29    | repair           |
| 14    | serving_surface          | 30    | ui_event         |
| 15    | portal                   |       |                  |

Names follow `Behavior.iff` STR# 245 ("entry points").

💡 **Precedence:** The engine looks for an OBJf with the same chunk ID as the OBJD. If it exists, the whole table comes from it and the OBJD "old tree ID" fields are ignored, even non-zero ones; there is no per-entry fallback. Only when no such OBJf exists does the engine build entries 0–29 from the OBJD fields. OBJD field 22 (FreeSO's `UsesFnTable`) plays no part in this choice.

---

## Chapter 3: BHAV Behaviors

### BHAV Overview

BHAV resources are the executable code of The Sims — VM subroutines that drive all gameplay operations.

| Property         | Value                 |
| ---------------- | --------------------- |
| Type code        | `BHAV`                |
| Header size      | 12 bytes (13 for TSO) |
| Instruction size | 12 bytes (fixed)      |
| Max instructions | 251                   |
| Byte order       | Little-endian         |

### Execution Model in Brief

> **Objects are event-driven at the top level, but BHAVs call each other freely.**

- The engine owns the main loop. It enters an object through its entry points (OBJf, or the OBJD fallback fields), and the Sim enters it through TTAB interactions.
- Inside a thread, every opcode ≥ 256 is a **subroutine call**. The VM pushes a new stack frame for the target BHAV and returns to the caller when the callee hits 254 (true) or 255 (false).
- The call stack lives in the thread. Each frame holds the tree ID, the instruction index, the stack object, the parameters and the locals.
- In the Maxis files, 62% of all BHAVs contain at least one call, 56,321 call instructions in total.

⚠️ Opcode `0x0001` is **Generic Sims Call**, a primitive. It is not "BHAV Call"; calls are encoded as opcodes ≥ 256 (see *Subroutine Address Ranges*).

### BHAV Classification

Analysis of 2,712 BHAVs across 126 objects reveals four behavioral types:

| Type       | %     | Entry Point  | Structure             | Purpose                    |
| ---------- | ----- | ------------ | --------------------- | -------------------------- |
| **ROLE**   | 52.4% | OBJf Main    | Polling loop + yields | Autonomy core (owns Sim)   |
| **FLOW**   | 45.0% | Internal     | Conditional branches  | Decision routing           |
| **ACTION** | 1.6%  | TTAB action  | Linear, no loops      | User interaction outcome   |
| **GUARD**  | 1.1%  | TTAB test    | Predicate, no yields  | Permission check (sync)    |

### Physical Structure

```text
BHAV Layout
┌─────────────────────────┐
│ Header (12 bytes)       │
├─────────────────────────┤
│ Instruction 0 (12B)     │
│ Instruction 1 (12B)     │
│ ...                     │
└─────────────────────────┘
```

### Header (12 bytes, signature 0x8002)

| Offset | Size | Field        | Description                                        |
| ------ | ---- | ------------ | -------------------------------------------------- |
| 0-1    | 2    | Signature    | Version marker (0x8000–0x8003)                     |
| 2-3    | 2    | Count        | Instruction count (0–251; Maxis files have 0–233) |
| 4      | 1    | Type         | Tree type (usually 0)                              |
| 5      | 1    | Args         | Parameter count (0–4 in practice, rarely 5)        |
| 6      | 1    | Locals       | Local variable count                               |
| 7      | 1    | Reserved     | Always zero (some tools read 6-7 as one u16 Locals) |
| 8-9    | 2    | Tree Version | Version number (meaning unconfirmed; 0 to over 100 in Maxis files) |
| 10-11  | 2    | Reserved     | Always zero                                        |

💡 For 0x8001 the engine caps Args and Locals at 4. A 0x8000 tree always gets 4 parameters and no locals.

**Signature Versions:**

| Signature | Count  | Notes        |
| --------- | ------ | ------------ |
| 0x8000    | 61     | Deprecated   |
| 0x8001    | 10     | Deprecated   |
| 0x8002    | 26,144 | **Standard** |
| 0x8003    | 0      | TSO only     |

💡 Counts cover every BHAV in the base game and all expansion packs. The engine has no separate 0x8003 path: it reads any signature from 0x8002 up with the 0x8002 layout.

### Instruction Format (12 bytes)

| Offset | Size | Field    | Description                  |
| ------ | ---- | -------- | ---------------------------- |
| 0-1    | 2    | Opcode   | Primitive or subroutine call |
| 2      | 1    | Addr1    | Next instruction on success  |
| 3      | 1    | Addr2    | Next instruction on failure  |
| 4-11   | 8    | Operands | Instruction-specific data    |

⚠️ **Opcode bit 15 is a flag**, not part of the opcode. The VM decodes `opcode & 0x7FFF`; when bit 15 is set, it hands the instruction to a separate handler instead of executing it normally. This is the breakpoint flag: the loader clears it on every instruction, then sets it again on instructions that have a breakpoint. 65 instructions in the Maxis files carry it on disk.

### Flow Control Addresses

| Address | Name  | Effect                 |
| ------- | ----- | ---------------------- |
| 254     | TRUE  | Return true to caller  |
| 255     | FALSE | Return false to caller |
| 251–253 | ERROR | Terminate with error   |
| 0–250   | —     | Next instruction index |

💡 **Two-address flow:** Instructions specify both success and failure paths. Code doesn't need to execute sequentially.

### Operand Interpretation

The 8-byte operand field has flexible interpretation depending on opcode:

- Individual bytes as single-byte operands
- Aligned pairs as 2-byte little-endian integers
- Complex references to external data containers

**Example operand structures:**

| Instruction   | Operand[0-3]                           | Operand[4-7]                                          |
| ------------- | -------------------------------------- | ----------------------------------------------------- |
| Expression    | LHS data (u16), RHS data (u16)         | flags, operator, LHS scope, RHS scope (one byte each) |
| Goto Slot     | Slot number (u16), number source (u16) | Flags                                                 |
| Animate       | Animation ID (u16), event local        | Source, flags, expected event count                   |
| Create Object | Object GUID (u32)                      | Position, flags, local for the new object ID          |

---

### Subroutine Address Ranges

When an instruction has an opcode ≥ 256, it's a subroutine call to another BHAV. The address space is divided into four regions:

| Range     | Hex         | Scope           | Ownership                |
| --------- | ----------- | --------------- | ------------------------ |
| 0-255     | 0x0000-00FF | —               | **Primitives only**      |
| 256-4095  | 0x0100-0FFF | **Global**      | Global.iff (all objects) |
| 4096-8191 | 0x1000-1FFF | **Local**       | Same IFF file (object)   |
| 8192-9000 | 0x2000-2328 | **Semi-global** | GLOB reference file      |

**Key concept:** The address region determines where to look for the target BHAV:

- **Global (256+):** Always in Global.iff
- **Local (4096+):** In the same IFF file as the calling BHAV
- **Semi-global (8192–9000):** In the shared semi-global file referenced by GLOB

The opcode **is** the target BHAV's chunk ID; nothing is subtracted.

⚠️ **Scope violations:** Opcodes above 9000 (0x2328) resolve to no tree.

---

### Key Primitives (Opcodes 0-255)

The VM provides ~50 built-in primitives covering simulation operations. **Expression (opcode 2) dominates:** 58% of all instructions in the Maxis files (215,618 of 368,756).

#### Complete Opcode Reference

| Op | Hex  | Name              | Category | Purpose                          |
|----|------|-------------------|----------|----------------------------------|
| 0  | 0000 | Sleep/Yield       | Control  | Pause N ticks                    |
| 2  | 0002 | **Expression**    | Math     | Arithmetic/comparison (**58%!**) |
| 4  | 0004 | Grab              | Object   | Pick up object                   |
| 5  | 0005 | Drop              | Object   | Put down object                  |
| 6  | 0006 | Change Article    | Sim      | Change suit/accessory            |
| 7  | 0007 | Refresh           | Looks    | Update graphic, lighting or room score |
| 8  | 0008 | Random            | Math     | Generate random number           |
| 11 | 000B | GetDistanceTo     | Position | Calculate distance               |
| 12 | 000C | GetDirectionTo    | Position | Calculate heading                |
| 13 | 000D | PushInteraction   | Control  | Queue interaction                |
| 14 | 000E | FindBestObject    | Control  | Search lot for object            |
| 17 | 0011 | IdleForInput      | Control  | Wait for user                    |
| 18 | 0012 | RemoveObject      | Object   | Delete from world                |
| 22 | 0016 | LookTowards       | Sim      | Face direction                   |
| 23 | 0017 | PlaySound         | Looks    | Audio effect                     |
| 25 | 0019 | AlterBudget       | Sim      | Add to or take from family funds |
| 26 | 001A | Relationship      | Sim      | Modify sim relationship          |
| 30 | 001E | Gosub Found Action | Control | Run the TTAB action chosen by Find Best Interaction (3) |
| 42 | 002A | CreateObject      | Object   | Instantiate object               |
| 44 | 002C | Animate           | Sim      | Play animation (suspends until done) |
| 45 | 002D | GotoRoutingSlot   | Position | Walk to position                 |
| 46 | 002E | Snap              | Position | Teleport to position             |

💡 Maxis' own primitive names are in `Behavior.iff` STR# 139 "Primitives" (e.g. 25 = Alter Budget, 44 = Animate Sim, 42 = Create New Object Instance).

#### Opcodes by Category

**Flow Control:** Sleep(0), PushInteraction(13), FindBestObject(14), IdleForInput(17), Gosub Found Action(30)

**Math:** Expression(2), Random(8)

**Object:** Grab(4), Drop(5), RemoveObject(18), CreateObject(42)

**Sim:** ChangeArticle(6), LookTowards(22), AlterBudget(25), Relationship(26), Animate(44)

**Position:** GetDistanceTo(11), GetDirectionTo(12), GotoRoutingSlot(45), Snap(46)

**Looks:** Refresh(7), PlaySound(23)

---

### Virtual Machine Threading Model

**Multi-threaded Execution:**

- Each object maintains its own execution thread
- Threads yield voluntarily: any primitive that reports *"still running"* (Sleep, Animate, routing, Idle for Input, Dialog, Reach) ends the thread's turn for this tick
- A thread that runs 10,000 instructions in one tick without yielding is stopped with an error
- Tick rate: 30 ticks = 1 simulated minute

**Data Scope Hierarchy:**

| Scope           | Lifetime          | Visibility                 |
| --------------- | ----------------- | -------------------------- |
| Per-invocation  | Call stack frame  | Parameters, locals, stack object |
| Per-object      | In-world lifetime | My object ID, temps, state, attributes |
| Per-file (IFF)  | Game session      | BCON, BHAV, STR#, GLOB ref |
| Global (shared) | Always            | Global.iff constants       |

💡 Each object owns exactly one thread, so the 8 temps belong to the object, not to a call: every BHAV the thread runs sees the same temps.

---

### Execution Model

#### Polling Loop Pattern (ROLE BHAVs)

ROLE BHAVs (52% of the 2,712-BHAV sample) follow this execution pattern:

```text
loop:
  Check state variables
  If changed → recompute decisions
  Check for user interaction → return to engine if pending
  Animate/idle (YIELDS control back to engine)
  Loop back (at most 10,000 instructions per tick without a yield)
```

#### Yield Points

A primitive suspends its thread by returning *"still running"*. The VM then stops that thread for the current tick and **re-executes the same instruction on the next tick**, so the BHAV does not loop by itself.

| Opcode | Name                     | Suspends while                                                      |
| ------ | ------------------------ | ------------------------------------------------------------------- |
| 0x0000 | Sleep                    | tick counter (a parameter) > 0                                      |
| 0x0011 | Idle For Input           | no user input / interaction arrives                                 |
| 0x001B | Go To Relative Position  | the Sim is routing                                                  |
| 0x002D | Go To Routing Slot       | the Sim is routing                                                  |
| 0x0024 | Dialog (private strings) | waiting for the player's answer (unless the *Continue* flag is set) |
| 0x002C | Animate                  | animation playing                                                   |
| 0x002F | Reach                    | reach animation playing                                             |

A few others (Generic Sims Call, Special Effect, Snap) pause for a single tick in some modes. Opcodes above 0x33 are not primitives in The Sims 1: the VM throws error 5, "Illegal primitive code".

**When BHAV yields:**
1. The primitive reports *"still running"*; the thread stops for this tick
2. Engine runs the other objects' threads
3. On the next tick the same instruction runs again
4. Polling loop continues once it reports true or false

#### State Communication

Separate objects communicate mainly via **attributes** and object data (state variables), and via interaction queues; calls only happen within a thread:

- Engine **SETS** state (user click, game event)
- ROLE BHAV **READS** state, decides action
- ACTION BHAV **WRITES** state, returns

---

## Chapter 4: BCON & TRCN Constants

### BCON: Behavioral Constants

BCON stores tunable integer values that behavior code references instead of hard-coded literals.

| Property    | Value            |
| ----------- | ---------------- |
| Type code   | `BCON`           |
| Max entries | 128 reachable from a BHAV (entry index is 7 bits); Maxis maximum is 121 |
| Entry size  | 2 bytes (signed) |

**Structure:**

| Offset | Size | Field                                                        |
| ------ | ---- | ------------------------------------------------------------ |
| 0      | 2    | Header (u16): bits 0–14 = count N, bit 15 = tunable (0x8000) |
| 2      | 2×N  | Constants (little-endian, 16-bit)                            |

💡 Tunable BCONs (flag 0x8000) can be overridden at startup by `GameData\Tuning.txt`.

### TRCN: Trait Constants (Labels)

TRCN provides human-readable labels and valid ranges for BCON constants.

| Property     | Value                           |
| ------------ | ------------------------------- |
| Type code    | `TRCN`                          |
| Relationship | Same resource ID as paired BCON |
| Required     | No (optional for tools)         |

**Header (16 bytes):**

| Offset | Size | Field                |
| ------ | ---- | -------------------- |
| 0      | 4    | Reserved (0)         |
| 4      | 4    | Version (1 in every Maxis file; the engine only checks ≥ 1) |
| 8      | 4    | Identifier (`TRCN`)  |
| 12     | 4    | Entry count          |

**Entry:**

| Field       | Size | Description                               |
| ----------- | ---- | ----------------------------------------- |
| Used        | 4    | 1 = entry in use (every Maxis entry is 1) |
| Constant ID | 4    | Unique number within the chunk            |
| Label       | var  | Null-terminated + 0xA3 padding            |
| Comment     | var  | Null-terminated + 0xA3 padding            |

**Version 1+ adds range validation:**

| Field         | Size | Description         |
| ------------- | ---- | ------------------- |
| Range enabled | 1    | 0 = no, 1 = yes     |
| Low range     | 2    | Minimum legal value |
| High range    | 2    | Maximum legal value |

---

## Chapter 5: TPRP Trait Properties

TPRP provides human-readable labels for BHAV parameters and local variables.

| Property     | Value                   |
| ------------ | ----------------------- |
| Type code    | `TPRP`                  |
| Relationship | Same ID as paired BHAV  |
| Required     | No (optional for tools) |

**Header (20 bytes):**

| Offset | Size | Field                |
| ------ | ---- | -------------------- |
| 0      | 4    | Reserved (0)         |
| 4      | 4    | Version (2 or 4 in Maxis files; engine reads 0–4) |
| 8      | 4    | Identifier (`TPRP`)  |
| 12     | 4    | Param count (N1)     |
| 16     | 4    | Local count (N2)     |

**Label Data:**

- Parameter labels (N1): Null-terminated, 0xA3-padded
- Local labels (N2): Same format
- Version 1+: u32 flag (meaning unknown)
- Version 2+: parameter flags, N1 bytes (0 or 1)
- Version 3+: u32 (unknown); version 4+: one more u32 (unknown)

---

## Chapter 6: TTAB Interactions

### TTAB Overview

TTAB (Tree Table) defines object interactions — generating pie menus and controlling autonomy.

| Property  | Value                    |
| --------- | ------------------------ |
| Type code | `TTAB`                   |
| Versions  | 2–9 in files; objects only use 8 and 9 (the game writes 9) |
| Related   | TTAs (menu text strings) |

### Header

| Offset | Size | Field                    |
| ------ | ---- | ------------------------ |
| 0-1    | 2    | Interaction count        |
| 2-3    | 2    | Version (2–9)            |
| 4      | 1    | Compression code (V9: 1) |

### Core Fields Per Interaction

| Field              | Size | Description                                    |
| ------------------ | ---- | ---------------------------------------------- |
| Action function    | 2    | BHAV ID to execute                             |
| Guard function     | 2    | Condition check BHAV ID (0 = none)             |
| Motive count       | 2/4  | u16 before V6, u32 from V6 (always 16)         |
| Flags              | 2/4  | u16 in V3, u32 from V4                         |
| String table index | 4    | TTAs menu text and interaction ID (V4+)        |
| Attenuation code   | 4    | 0–4 (V6+)                                      |
| Attenuation value  | 4    | Float, used when the code is 0                 |
| Autonomy           | 4    | Autonomy threshold, 0 = never autonomous (V4+) |
| Join index         | 4    | Group interaction ID, −1 = none (V5+)          |

### Flags Bitfield

| Bit | Meaning                                                   |
| --- | --------------------------------------------------------- |
| 0   | Accessible to visitors                                    |
| 1   | Joinable (group interaction)                              |
| 2   | Run immediately                                           |
| 3   | Allow consecutive repeats                                 |
| 4   | NOT accessible to child                                   |
| 5   | Visitors may use it on some lots without bit 0            |
| 6   | NOT accessible to adult                                   |
| 7   | Debug (never autonomous; menu text gets a `*` prefix)     |
| 8   | Auto-first-select (FreeSO name, not confirmed)            |
| 9   | Enable for cats (Unleashed)                               |
| 10  | Enable for dogs (Unleashed)                               |

### Motive Entries (16 per interaction)

| Index | Motive  | Index | Motive  |
| ----- | ------- | ----- | ------- |
| 3     | Mood    | 9     | Bladder |
| 5     | Energy  | 13    | Room    |
| 6     | Comfort | 14    | Social  |
| 7     | Hunger  | 15    | Fun     |
| 8     | Hygiene |       |         |

Indices 0 and 10 are also used by a few Maxis objects.

**Motive Entry Fields (V6+; earlier versions store only Delta):**

| Field          | Size | Description           |
| -------------- | ---- | --------------------- |
| Minimum        | 2    | Threshold value       |
| Delta          | 2    | Change amount claimed |
| Character type | 2    | Personality modifier  |

💡 **Objects lie:** Objects often claim motive benefits they don't actually deliver.

### Attenuation Settings

| Code | Setting  | Falloff per distance (default)     |
| ---- | -------- | ---------------------------------- |
| 0    | Custom   | Uses the entry's attenuation value |
| 1    | None     | 0                                  |
| 2    | Low      | 0.002                              |
| 3    | Moderate | 0.02                               |
| 4    | High     | 0.1                                |

Attenuation reduces an interaction's autonomy score with distance; it does not hide the menu entry. Visitors use a separate set of values (same defaults). Unknown codes use 0.02.

---

### Guard & Action Pattern

Each TTAB interaction follows a **"guard + action" pattern:**

**Guard BHAV (Condition Check):**

- **Type**: Optional (0 = no guard; the interaction is then offered without a check, subject to the flags)
- **Scope**: Private, semi-global or global BHAV
- **Executed**: When the game checks whether to offer the interaction
- **Returns**: True = show in menu, False = hide
- **Constraint**: Must finish without blocking (internal VM error 0x44F, "Check tree primitive blocked completion.")

**Action BHAV (Execution):**

- **Type**: Hard reference (required)
- **Scope**: Private or semi-global in Maxis files (any BHAV ID works)
- **Executed**: Once per interaction selection
- **Returns**: Completion status
- **Purpose**: Perform the actual game action

⚠️ **Design implication:** An action ID that has no BHAV fails at runtime; a guard of 0 is valid.

---

### Reference Types Generated

Each TTAB entry generates references to three resources:

| Reference Type  | Size | Purpose                      | Optional |
| --------------- | ---- | ---------------------------- | -------- |
| **Guard BHAV**  | 2    | Condition check (show/hide)  | Yes (0 = none) |
| **Action BHAV** | 2    | Interaction behavior         | No       |
| **TTAs Index**  | 4    | Menu text localization (V4+) | Yes      |

**Reference Scope:**

- References can point to private (4096–8191), semi-global (8192–9000) or global (256–4095) BHAVs
- Maxis actions are private or semi-global; guards use all three, or 0

**Typical Reference Counts:**

| Object Size | Interactions | References |
| ----------- | ------------ | ---------- |
| Small       | 1–3          | 2–6        |
| Medium      | 4–8          | 8–16       |
| Large       | 10–15        | 20–30+     |

💡 **Example:** AlarmClock has 2 interactions: 2 action BHAVs, 2 guard BHAVs and the TTAs strings.

---

## Chapter 7: GLOB Semi-Globals

### GLOB Overview

GLOB references a shared semi-global IFF file containing common resources.

| Property  | Value            |
| --------- | ---------------- |
| Type code | `GLOB`           |
| Limit     | One per IFF file (only the first GLOB chunk is read) |
| Common ID | 128 (the engine ignores the ID; some Maxis files use 1) |

### GLOB Structure

| Offset | Size | Description                            |
| ------ | ---- | -------------------------------------- |
| 0      | var  | Semi-global filename (various formats) |
| var    | opt  | Filler (0xA3 padding)                  |

### String Encoding Formats

| Format   | Detection (engine)      | Structure                        |
| -------- | ----------------------- | -------------------------------- |
| C string | Last byte of chunk is 0 | Text + null terminator           |
| Pascal   | Last byte is not 0      | Length byte + text + 0xA3 filler |

**Examples:**

- "CarGlobals" → carglobals.iff
- "PersonGlobals" → personglobals.iff

The reference is case-insensitive.

---

## Chapter 8: SLOT Routing Positions

### SLOT Overview

SLOT defines character routing and approach positions for objects — where Sims stand, sit, or navigate to when using an object — and container positions where the object holds other objects.

| Property  | Value             |
| --------- | ----------------- |
| Type code | `SLOT`            |
| Versions  | 4, 6, 7, 8, 9, 10 |
| Unit      | 1/16 of a tile    |

### Header (16 bytes)

| Offset | Size | Field                             |
| ------ | ---- | --------------------------------- |
| 0      | 4    | Reserved (0)                      |
| 4      | 4    | Version                           |
| 8      | 4    | Identifier (`TOLS` little-endian) |
| 12     | 4    | Slot count                        |

### Slot Types

| Type | Frequency | Purpose                        |
| ---- | --------- | ------------------------------ |
| 0    | 35.4%     | Container slots (where objects are put) |
| 1    | 0.8%      | Position-only slots (beds, toilets…)    |
| 3    | 63.8%     | Routing (character navigation)          |

### Core Slot Descriptor

| Offset | Size | Field          | Description             |
| ------ | ---- | -------------- | ----------------------- |
| 0      | 2    | type           | 0, 1, or 3              |
| 2      | 4    | xoffset        | X position (float)      |
| 6      | 4    | yoffset        | Y position (float)      |
| 10     | 4    | altoffset      | Z/height (float)        |
| 14     | 4    | standing       | Standing preference     |
| 18     | 4    | sitting        | Sitting preference      |
| 22     | 4    | ground         | Lying preference        |
| 26     | 4    | rsflags        | Routing/facing flags    |
| 30     | 4    | snaptargetslot | Target slot (-1 = none) |

**Additional fields by version:**

| Version | Bytes | Added Field(s)                                            |
| ------- | ----- | --------------------------------------------------------- |
| 4       | 34    | snaptargetslot                                            |
| 5/6     | 54    | min, max, optimal proximity + 2 unknown i32               |
| 7       | 58    | gradient (float)                                          |
| 8       | 62    | height (surface code)                                     |
| 9       | 66    | facing (−3 anywhere, −2 towards object, −1 away, 0–7 dir) |
| 10      | 70    | resolution                                                |

Before version 10, proximities are in whole tiles and the engine multiplies them by 16 when loading.

### rsflags Bit Definitions

| Bit | Value | Meaning              |
| --- | ----- | -------------------- |
| 0   | 1     | N (0°)               |
| 1   | 2     | NE (45°)             |
| 2   | 4     | E (90°)              |
| 3   | 8     | SE (135°)            |
| 4   | 16    | S (180°)             |
| 5   | 32    | SW (225°)            |
| 6   | 64    | W (270°)             |
| 7   | 128   | NW (315°)            |
| 8   | 256   | Allow any rotation   |
| 9   | 512   | Absolute coordinates (v9+); before v9 the engine reads it as "face anywhere" |
| 10  | 1024  | Before v9 only: face away from object (replaced by the facing field)        |
| 11  | 2048  | Ignore rooms         |
| 12  | 4096  | Snap to direction    |
| 13  | 8192  | Random scoring       |
| 15  | 32768 | Allow different altitudes (used in v10 files) |
| 16  | 65536 | Use average object location (used in v10 files; FreeSO name, not confirmed) |

### Preference Values

| Value     | Meaning           |
| --------- | ----------------- |
| 0         | Disabled          |
| 1         | Weak preference   |
| 10        | Moderate          |
| 100, 1000 | Strong preference |
| 2, 9      | Also used by Maxis |

**Example:**

```text
standing=1, sitting=1000, ground=0
→ Character strongly prefers sitting
→ Will not lie down
→ Standing is low priority
```

### Coordinate System

| Axis | Direction       | Unit      |
| ---- | --------------- | --------- |
| X    | Positive = left | 1/16 tile |
| Y    | Positive = back | 1/16 tile |
| Z    | Height          | 1/16 tile |

Reference point is object center (0, 0, 0).

---

## Chapter 10: Reference Semantics

### Overview

Objects define behavior through **resource references** — pointers to BHAV code, string data, graphics, and constants. This chapter documents which fields contain references and how the system resolves them.

### Reference Types

| Type            | Byte Size | Purpose                   | Scope             |
| --------------- | --------- | ------------------------- | ----------------- |
| **BHAV ID**     | 2         | Subroutine address        | 256–9000 (0x100–0x2328) |
| **Resource ID** | 2         | Graphics, animation, text | Per-file ID       |
| **STR Index**   | 2–4       | String table lookup       | Per-file IFF      |
| **GLOB Ref**    | Variable  | Semi-global IFF filename  | File system       |

---

### OBJD Reference Fields

OBJD contains 30+ reference fields driving object behavior:

#### Entry Points (6 core fields)

Offsets are **field indices** (byte offset = index × 2), the same convention as Chapter 1.

| Field                      | Offset | Size | Target | Purpose                 |
| -------------------------- | ------ | ---- | ------ | ----------------------- |
| `BHAV_Init`                | 43     | 2    | BHAV   | Object initialization   |
| `BHAV_MainID`              | 5      | 2    | BHAV   | Main loop behavior      |
| `BHAV_Load`                | 47     | 2    | BHAV   | Household load          |
| `BHAV_Cleanup`             | 52     | 2    | BHAV   | Shutdown cleanup        |
| `BHAV_QueueSkipped`        | 60     | 2    | BHAV   | Queue skip response     |
| `BHAV_AllowIntersectionID` | 21     | 2    | BHAV   | Multi-tile intersection |

#### Lifecycle Events

| Field                         | Offset | Size | Target | Purpose                   |
| ----------------------------- | ------ | ---- | ------ | ------------------------- |
| `BHAV_Place`                  | 44     | 2    | BHAV   | Object placement          |
| `BHAV_Portal`                 | 17     | 2    | BHAV   | Door/portal activation    |
| `BHAV_LevelInfo`              | 53     | 2    | BHAV   | Level information request |
| `BHAV_RoomChange`             | 50     | 2    | BHAV   | Room changed (moved)      |
| `BHAV_DynamicMultiTileUpdate` | 78     | 2    | BHAV   | Tile update               |

💡 These OBJD fields are only used when the object has no OBJf chunk. The engine then copies them into the same entry table that OBJf would fill.

#### Slot & Graphics

| Field              | Offset | Size | Target | Purpose                |
| ------------------ | ------ | ---- | ------ | ---------------------- |
| `SlotID`           | 20     | 2    | SLOT   | Routing positions      |
| `BaseGraphicID`    | 3      | 2    | DGRP   | Default state graphics |
| `NumGraphics`      | 4      | 2    | DGRP   | Total animation states |
| `ThumbnailGraphic` | 75     | 2    | DGRP   | Catalog thumbnail (graphic number, not a sprite ID) |

#### String Resources

| Field              | Offset | Size | Target | Purpose                            |
| ------------------ | ------ | ---- | ------ | ---------------------------------- |
| `BodyStringID`     | 19     | 2    | STR#   | Body strings (person objects only) |
| `CatalogStringsID` | 41     | 2    | CTSS   | Catalog name and description       |

#### Constants & Tables

| Field              | Offset | Size | Target | Purpose                                   |
| ------------------ | ------ | ---- | ------ | ----------------------------------------- |
| `TreeTableID`      | 7      | 2    | TTAB   | Interactions (pie menu)                   |
| `AnimationTableID` | 13     | 2    | STR#   | Animation name list                       |
| `InteractionGroup` | 8      | 2    | —      | Interaction group number (not a chunk ID) |

---

### BHAV Reference Patterns

#### Subroutine Calls (Opcodes ≥ 256)

When a BHAV instruction has opcode ≥ 256, it's a **call to another BHAV**:

**Call Pattern:**

```
Instruction opcode = target_BHAV_ID

Example:
  Opcode 4096 = BHAV ID 4096 (local range)
  Opcode 256  = BHAV ID 256 (global range)
```

**Address Decoding:**

| Range     | Call Type   | Computation                           |
| --------- | ----------- | ------------------------------------- |
| 256–4095  | Global call | target = opcode (in Global.iff)       |
| 4096–8191 | Local call  | target = opcode (same IFF file)       |
| 8192–9000 | Semi-global | target = opcode (in GLOB file)        |

#### Operand References (Opcode < 256)

Some operands encode references to external resources:

| Primitive Opcode   | Operand Encoding    | Reference Type                                                 |
| ------------------ | ------------------- | -------------------------------------------------------------- |
| 2 (Expression)     | Operand[0-1], [2-3] | BCON table + entry when the scope byte (6 / 7) is 26 "Constant" |
| 44 (Animate)       | Operand[0-1] + [4]  | Animation name index; byte 4 picks the list (0 = object's own) |
| 42 (Create Object) | Operand[0-3]        | Object GUID or instance                                        |
| 41 (Set Balloon)   | Operand[2-3]        | Balloon icon index + icon group (no string reference)          |

💡 **Constant encoding:** for scope 26 the data word holds the file in bits 13–15 (0 private → BCON 4096+, 1 semi-global → 8192+, 2 global → 256+), the table in bits 7–12 (BCON ID = base + table) and the entry in bits 0–6.

**Reference Classification:**

- **Hard references:** BHAV subroutine calls (required to exist)
- **Soft references:** STR lookups (BCON lookups are hard: a missing constant is error 46)
- **Conditional references:** Created objects (instantiation-time)

---

### TTAB Reference Extraction

TTAB defines pie menu interactions with embedded BHAV references:

**Per-Interaction References:**

| Field                | Bytes | Purpose          | Scope              |
| -------------------- | ----- | ---------------- | ------------------ |
| `Guard Function`     | 2     | Condition check  | Any BHAV ID (0 = none)      |
| `Action Function`    | 2     | Interaction exec | Any BHAV ID (usually local) |
| `String Table Index` | 4     | Menu text        | TTAs string IDs             |

**Reference Generation:**

```
Per interaction: 2 BHAV references (guard + action) + optional TTAs
Typical object:  4–8 interactions = 8–16 BHAV refs + 4–8 TTAs refs
```

---

### SPR/DGRP Reference Extraction

SPR/SPR2 graphics resource reference PALT (palette):

**SPR → PALT Mapping:**

| Field      | Purpose                | Reference Type |
| ---------- | ---------------------- | -------------- |
| Palette ID | Color table for sprite | Hard reference |

**DGRP → Sprite Mapping:**

| Field    | Purpose              | Reference Type |
| -------- | -------------------- | -------------- |
| Image ID | SPR/SPR2 resource ID | Hard reference |

**Graphics Extraction Priority:**

1. OBJD.BaseGraphicID → DGRP (default state)
2. DGRP entries → SPR/SPR2 (animation frames)
3. SPR/SPR2 entries → PALT (color palette)

---

### STR# Reference Extraction

String resources are scattered throughout object definitions:

**STR# Reference Sources:**

| Source     | Field              | String Type         | Purpose             |
| ---------- | ------------------ | ------------------- | ------------------- |
| OBJD       | BodyStringID       | Body strings        | Person outfit/skin data |
| OBJD       | CatalogStringsID   | CTSS (catalog text) | Buy mode display    |
| TTAB       | String Table Index | Menu text (TTAs)    | Pie menu options    |
| TPRP       | Label entries      | Param/local names   | Editor labels for the BHAV with the same ID |

**Expected Frequencies:**

- Every object: 1 CTSS (catalog text)
- Interactive objects: +1 STR# per 2–4 interactions (menu text)
- Edited BHAVs: +1 TPRP each (optional, editor only)

---

### GLOB Semi-Global Resolution

GLOB references a shared semi-global IFF file:

**GLOB Resolution Chain:**

```
GLOB name (C string or Pascal string)
  ↓
Prefix path + name, lowercased
  ↓
Already open? → reuse cached file; else open it (semi-global files ship in GameData\Global\Global.far)
  ↓
Semi-global BHAV/BCON (0x2000–0x2328) available to every object whose GLOB names that file
```

**Common Semi-Globals:**

| Filename                        | Scope              | Contents                         |
| ------------------------------- | ------------------ | -------------------------------- |
| PersonGlobals.iff               | Sims (183 objects) | Person init/main and shared code |
| ArtGlobals.iff                  | Paintings          | Shared painting code             |
| LightGlobals.iff                | Lamps              | Light init/shared code           |
| CarGlobals.iff                  | Cars               | Car portal, drive away, carpool  |
| DogGlobals.iff / CatGlobals.iff | Pets (Unleashed)   | Animal behavior                  |

💡 Global.iff itself is the global file, not a semi-global. The base game and expansions ship 24 semi-global files, all in `Global.far`.

---

### Reference Validation Rules

**Hard Reference Rules:**

1. **Must exist in scope:** Dangling pointers = object doesn't work
2. **Any scope:** TTAB entries may name local, semi-global or global BHAVs
3. **Recursion is allowed:** a BHAV may call itself; a runaway loop hits the 10,000-instruction limit
4. **GUID uniqueness:** Only one OBJD per GUID globally (silently hides duplicates)

**Soft Reference Rules:**

1. **BCON is not optional:** a missing table or entry raises error 46 "Invalid constant."
2. **Optional STR#:** Missing string = blank text (graceful fallback)
3. **GLOB file missing:** loads silently, but every semi-global call or constant then raises a VM error

---

### Reference Scope Diagram

```text
OBJECT REFERENCE SCOPES

┌──────────────────────────────────────────────────────────┐
│                     OBJECT FILE (IFF)                    │
│  ┌────────────────────────────────────────────────────┐  │
│  │                   LOCAL SCOPE                       │  │
│  │         (Addresses 4096–8191)                       │  │
│  │  ┌──────────────────────────────────────────────┐  │  │
│  │  │ BHAV 4096: Init (called from OBJD)           │  │  │
│  │  │ BHAV 4097: Main                              │  │  │
│  │  │ BHAV 4098: Guard (called from TTAB)          │  │  │
│  │  │ BHAV 4099: Action (called from TTAB)         │  │  │
│  │  └──────────────────────────────────────────────┘  │  │
│  │                       │                             │  │
│  │         ┌─────────────┴─────────────┐              │  │
│  │         ▼                           ▼              │  │
│  │  ┌──────────────────────┐  ┌─────────────────┐    │  │
│  │  │ BCON 4096-4159       │  │ STR# Index 0-N  │    │  │
│  │  │ (Constants)          │  │ (Menu text)     │    │  │
│  │  └──────────────────────┘  └─────────────────┘    │  │
│  │                                                     │  │
│  │  ┌──────────────────────────────────────────────┐  │  │
│  │  │ TTAB Interaction Table                       │  │  │
│  │  │ ┌────────────────────────────────────────┐  │  │  │
│  │  │ │ Interaction 0: Guard=4098, Action=4099│  │  │  │
│  │  │ │ Interaction 1: Guard=4100, Action=4101│  │  │  │
│  │  │ └────────────────────────────────────────┘  │  │  │
│  │  └──────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────┘  │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │ GLOBAL REFERENCES (Addresses 256–4095)             │  │
│  │  ↓ Global.iff                                      │  │
│  │  BHAV 256: set graphic (shared)                    │  │
│  │  BHAV 261: SetComfort (shared)                     │  │
│  └────────────────────────────────────────────────────┘  │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │ SEMI-GLOBAL REFERENCES (Addresses 8192–9000)       │  │
│  │  ↓ GLOB reference → CarGlobals.iff                │  │
│  │  BHAV 8192: shared main (shared across cars)      │  │
│  │  BHAV 8193: Leave? (shared across cars)           │  │
│  └────────────────────────────────────────────────────┘  │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │ PRIMITIVES (Opcodes 0–255)                         │  │
│  │  Built-in VM operations (no external refs)         │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

---

## Chapter 11: Virtual Machine

### VM Overview

The SimAntics Virtual Machine executes BHAV subroutines to drive all gameplay — a cooperative engine with one VM thread per object.

| Property      | Value                           |
| ------------- | ------------------------------- |
| Architecture  | Cooperative; one VM thread (call stack) per object |
| Tick rate     | 30 ticks = 1 simulated minute   |
| Scheduling    | Per-object threads, yield-based |

### Core Architectural Principle

> **Event-driven entry, call-driven execution.** The engine owns the main loop and enters BHAVs on events; inside a thread, BHAVs call each other through opcodes ≥ 256.

This means:
- Objects communicate with each other via state variables (attributes)
- OBJf maps lifecycle events to BHAV entry points
- The polling loop pattern dominates (52% of the 2,712-BHAV sample)

### OBJf Entry Points

The OBJf chunk is THE entry point mechanism — it maps lifecycle events to BHAV IDs:

| Event   | ID | When Called            | Purpose               |
| ------- | -- | ---------------------- | --------------------- |
| Init    | 0  | Object creation        | Setup state variables |
| **Main**| 1  | **Thread start** (runs for the object's lifetime, yielding each tick) | Primary controller |
| Load    | 2  | Save file loaded, only if the saved object version differs from OBJD field 49 | Update saved state |
| Cleanup | 3  | Object deletion, or a Sim's interaction with it aborted | Free resources |
| Queue Skipped | 4 | Queued interaction skipped | React to the skip |

There is no separate reset entry: Init (0) also runs when an object is reset.

💡 **To understand any object:** Find OBJf Event 1 (Main) → that BHAV ID is the autonomy core.

### Threading Model

| Property     | Description                        |
| ------------ | ---------------------------------- |
| Threading    | Each object has its own thread     |
| Cooperation  | Threads yield voluntarily per tick |
| Tick         | 30 ticks per game minute; real-time speed depends on game speed |

### Subroutine Address Ranges

| Range     | Hex         | Type                    |
| --------- | ----------- | ----------------------- |
| 0–255     | 0x0000–00FF | Primitives (built-in)   |
| 256–4095  | 0x0100–0FFF | Global (Global.iff)     |
| 4096–8191 | 0x1000–1FFF | Local (object file)     |
| 8192–9000 | 0x2000–2328 | Semi-global (GLOB file) |

### Data Scopes

**Per-Invocation (Stack Frame):**

- Parameters, locals, stack object (a called tree starts with the caller's stack object)

**Per-Object (one thread per object):**

- My object ID, 8 temps, definition, attributes, motives, slots

**Per-File (IFF Scope):**

- Constants, subroutines, strings, semi-global ref

**Global (Shared):**

- Global.iff constants and subroutines; simulation globals (time of day etc.)

Literals live in the instruction operand itself.

### Key Primitives (Opcodes 0-255)

**Core:**

| Op  | Hex  | Name             | Purpose                         |
| --- | ---- | ---------------- | ------------------------------- |
| 0   | 0000 | Sleep                 | Wait N ticks                    |
| 1   | 0001 | Generic Sims Call     | Call a built-in engine routine  |
| 2   | 0002 | Expression            | Arithmetic/comparison (**58%**) |
| 3   | 0003 | Find Best Interaction | Select optimal action           |
| 4   | 0004 | Grab                  | Acquire object                  |
| 5   | 0005 | Drop                  | Release object                  |
| 8   | 0008 | Random Number         | Random number                   |

**Animation & Display:**

| Op  | Hex  | Name                  | Purpose                         |
| --- | ---- | --------------------- | ------------------------------- |
| 6   | 0006 | Change Suit/Accessory | Change suit/accessory           |
| 7   | 0007 | Refresh               | Update graphic/light/room score |
| 22  | 0016 | Look Towards          | Change facing                   |
| 41  | 0029 | Set Balloon/Headline  | Thought/speech bubble           |
| 44  | 002C | Animate Sim           | Play animation                  |

**Navigation:**

| Op  | Hex  | Name              | Purpose            |
| --- | ---- | ----------------- | ------------------ |
| 11  | 000B | Get Distance To   | Calculate distance |
| 12  | 000C | Get Direction To  | Calculate heading  |
| 45  | 002D | Go To Routing Slot | Move to position  |
| 46  | 002E | Snap              | Align to position  |

**Object Management:**

| Op  | Hex  | Name                       | Purpose            |
| --- | ---- | -------------------------- | ------------------ |
| 18  | 0012 | Remove Object Instance     | Delete object      |
| 42  | 002A | Create New Object Instance | Instantiate object |
| 43  | 002B | Drop Onto                  | Place on surface   |

Names follow `Behavior.iff` STR# 139 "Primitives".

### Instruction Statistics

| Category    | Count   | Percentage |
| ----------- | ------- | ---------- |
| Expression  | 215,618 | **58%**    |
| Animate Sim | 22,777  | 6%         |
| Play Sound  | 9,721   | 3%         |
| Routing     | 4,235   | 1%         |
| BHAV calls  | 56,321  | 15%        |
| Other       | 60,084  | 16%        |
| **Total**   | 368,756 | 100%       |

Counted over all 26,215 BHAVs in the Maxis data (base game and all expansions).

Expression (arithmetic/comparison) dominates — over half of all instructions.

### Key Parsing Insights

1. **Every instruction has TWO exit paths** (true/false pointers) — code is a graph, not linear
2. **Opcode ≥ 256 = subroutine call** — the opcode value IS the BHAV ID
3. **Operand field (8 bytes) is context-dependent** — interpretation varies by opcode
4. **0xFE/0xFF pointers = return** — special flow control values (254=true, 255=false)
5. **Opcode 0x0001 is Generic Sims Call, not a BHAV call** — calls are always opcodes ≥ 256

### Global Subroutines (Samples)

| ID  | Name              | Purpose             |
| --- | ----------------- | ------------------- |
| 256 | Set graphic       | Display change      |
| 261 | SetComfort        | Add to or set Comfort |
| 266 | SetEnergy         | Add to or set Energy  |
| 280 | Idle              | Sleep for N ticks   |
| 370 | Animated idle for | Timed pause         |
| 419 | Wander            | Autonomous movement |

---

## Cross-Reference Diagram

```text
OBJECT SYSTEM ARCHITECTURE

┌─────────────────────────────────────────────────────────────┐
│                         OBJD                                 │
│              (Object Definition - Master)                    │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ GUID │ Price │ Categories │ Graphics │ Type        │    │
│  └───────────────────────┬─────────────────────────────┘    │
│                          │                                   │
│          ┌───────────────┼───────────────┐                  │
│          ▼               ▼               ▼                  │
│    ┌──────────┐    ┌──────────┐    ┌──────────┐            │
│    │   OBJf   │    │   TTAB   │    │   SLOT   │            │
│    │  Entry   │    │ Interact │    │ Routing  │            │
│    │  Points  │    │  Menus   │    │ Positions│            │
│    └────┬─────┘    └────┬─────┘    └──────────┘            │
│         │               │                                   │
│         ▼               ▼                                   │
│    ┌──────────┐    ┌──────────┐                            │
│    │   BHAV   │    │   TTAs   │                            │
│    │ Behavior │    │Menu Text │                            │
│    │   Code   │    │          │                            │
│    └────┬─────┘    └──────────┘                            │
│         │                                                   │
│         ▼                                                   │
│    ┌──────────┐    ┌──────────┐                            │
│    │   BCON   │◀───│   TRCN   │                            │
│    │Constants │    │  Labels  │                            │
│    └──────────┘    └──────────┘                            │
│                                                             │
│    ┌──────────┐                                            │
│    │   GLOB   │───▶ Semi-global IFF (shared resources)     │
│    └──────────┘                                            │
└─────────────────────────────────────────────────────────────┘

VIRTUAL MACHINE EXECUTION

┌─────────────────────────────────────────────────────────────┐
│               VM SCHEDULER (one tick at a time)              │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐        │
│  │ Thread  │  │ Thread  │  │ Thread  │  │ Thread  │  ...   │
│  │ (Obj 1) │  │ (Obj 2) │  │ (Obj 3) │  │ (Obj N) │        │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘        │
│       │            │            │            │              │
│       └────────────┴────────────┴────────────┘              │
│                          │                                   │
│                          ▼                                   │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              SUBROUTINE ADDRESS SPACE                │    │
│  │  0x0000-00FF: Primitives (0x00-0x33 implemented)    │    │
│  │  0x0100-0FFF: Global subroutines (Global.iff)       │    │
│  │  0x1000-1FFF: Local subroutines (object file)       │    │
│  │  0x2000-2328: Semi-global subroutines (GLOB ref)    │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

---

_Part III Complete — Continue to [Part IV: Graphics & Animation](Part_IV_Graphics.md)_
