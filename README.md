# Traps Rebalanced
*A Mod for Baldur’s Gate: Enhanced Edition and Baldur’s Gate II: Enhanced Edition*

**Author:** N1
**Version:** v1.0
**Requires:** BGEE or BG2EE
**Installation:** WeiDU

---

## 1. Overview

Forum link for detailed trap descriptions, questions, and feedback:
https://www.gibberlings3.net/forums/topic/40618-traps-rebalanced-set-snare-mod/

**Traps Rebalanced** strives to transform traps from a cheesy boss-deleter into a reliable, tactical tool for normal adventuring by making them stronger against large groups of enemies but weaker when stacked. Thieves gain two new abilities — **Set Basic Traps** and **Set Advanced Traps** — which allow them to deploy a total of six unique traps.

**Features include:**
- **More traps:** Guaranteed success when setting traps and increased traps/day.
- **Tactical trap usage:** High burst damage is replaced with lingering, non-stacking effects.
- **Better AoE/Weaker burst:** All traps have a delay before they activate. This lets multiple enemies enter the AoE before they detonate, while letting bosses and mages pre-buff (especially with SCS).
- **Trap mastery:** Trap power scales smoother with level, and increasing Set Snare skill beyond 100 unlocks access to more powerful Advanced Traps.

Players may keep the original Set Snare. The Bounty Hunter’s **Set Special Snare** and HLAs are untouched.

For detailed trap descriptions, see [Trap Descriptions](N1TrapRB/TrapDescriptions.md)


---

## 2. Installation

This is a WeiDU mod. To install:

1. Extract the mod archive into your BGEE or BG2EE installation directory (where `Baldur.exe` is located).
2. Run `setup-N1TrapRB.exe`.
3. Follow the on-screen prompts to select components.
4. To uninstall, run the same executable again and choose **Uninstall**.

---

## 3. Compatibility and Install Order

- Compatible with BGEE and BG2EE. Not tested with other EE games or EET.
- Not compatible with the original Baldur’s Gate.
- Makes minimal changes and should be compatible with most other mods, including those that modify thief traps.
- Save-game compatible; however, changes by **Modify Set Snare Gain Per Level** only applies to levels gained *after* installation.
- Compatible with custom kits, though all kits will gain these traps regardless of restrictions.

**Install Order:**
As a rule of thumb, install this mod later in your order, except for the third option in *Modify Set Snare Gain Per Level*.
Detailed instructions are provided in each component description where necessary.

---

## 4. Components

### Aura Cleansing and Guaranteed Set Snare
*(Required for Core Component)*

Choose either, none, or both of these features. Does not affect original traps.
- Adds a brief **Aura Cleansing (4 seconds)** when using Set Basic or Advanced Traps.
- Grants **+100 to Set Snare** for 3 rounds when using Set Basic or Advanced Traps, guaranteeing success within that time.

---

### Trap Rebalancing – Core Component

Adds six new traps:

**Basic Traps**
- **Smoke Trap** – Obscuring cloud that hinders vision, granting special advantages to thieves.
- **Poison Trap** – Releases poison arrows that damage and poison foes.

**Advanced Traps**
- **Stinking Cloud Trap** – Knocks enemies down on failed saves.
- **Holy Trap** – Damages and holds undead.
- **Shredder Trap** – Explodes into shrapnel, reducing physical resistances.
- **Cold Trap** – Fires multiple cones of cold at nearby enemies.

**Install Order:** Install after mods that change the Set Snare description. Otherwise, order does not matter.

---

### Modify Set Snare Gain Per Level

Adjusts how thieves gain trap uses per level. Only affects the **Set Snare** ability, not **Set Special Snare** or other modded traps.

**Options:**
1. **No change** – Default BGEE behavior.
2. **Thieves no longer gain original traps** – Prevents Set Snare gains from normal leveling.
3. **Thieves gain additional uses of new traps instead** *(Recommended)* – Grants basic and advanced traps at levels 6, 11, and 16. Only affects kits that normally gain Set Snare.

**Install Order:** Must be installed *after* any modded classes to affect them.
**Important:** If installed after mods that remove Set Snare (e.g., *Might and Guile*), option 3 will have no effect.

---

### More Skill Points Per Level

Increases the number of thieving skill points per level:
- 5 points
- 7 points
- 10 points

**Install Order:** After kits and other thief revisions.
*(This component must be installed after any mods that add kits or modify skill point gain to take effect.)*

---

### Remove Traps on Rest

Automatically removes all active traps when the party rests.

---

## 5. Known Issues / Bug Reporting

- You need to rest once before the new traps appear. There’s also a short delay before traps are gained, and traps are cleared after resting.
- The normal limit of 7 traps does not apply to the new traps but still applies to standard ones.
- The **Remove Traps on Rest** component only works for traps in the same area.
- All custom kits gain these traps regardless of restrictions.

You can reach me on the G3 forums:
https://www.gibberlings3.net/forums/topic/40618-traps-rebalanced-set-snare-mod/
or on Discord @N1.
Please @me or DM if you encounter a bug, spelling error, or balance issue.

---

## 6. Credits

**Mod design and implementation:** N1
**Testing and feedback:** [Contributors / Playtesters]

**Special thanks to:**
- The Infinity Engine Modding Community for all the resources and guides!
- **DnD Detective** for his modding tutorial – [YouTube](https://www.youtube.com/watch?v=8WnieiljK18)
- **DavidW** for his excellent WeiDU guide – [Documentation](https://gibberlings3.github.io/Documentation/readmes/weiducourse/weiducourse_0.html)
- The Discord community, especially **CamDawg** for helpful replies.

**Resources used:**
- BGForge
- CamDawg’s Level Select-O-Matic
- Argent77’s Add_kit_ex

This mod is released under a free-use license. It may be mirrored or translated provided credit is given and files remain unaltered.

---

## 7. Version History

**v1.0** – Initial public release.

---

*End of File*
