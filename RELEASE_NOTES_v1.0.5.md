## PUPHQ v1.0.5

- **Level sync aware oils:** Auto Repair no longer tries to equip or use an Automaton Oil whose level requirement is above your current (level-synced) level. Oils that are too high show greyed out with their level in the oil list. `/puphq debug` prints your level and each oil's requirement.
- **Ammo slot lock during Auto Repair:** when a repair starts, PUPHQ sends a disable command for the Ammo slot to LuAshitacast and NeoSwap so nothing swaps the oil out, then re-enables the slot once the repair has gone off.
