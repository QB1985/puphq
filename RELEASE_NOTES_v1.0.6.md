## PUPHQ v1.0.6

- **Level sync fix:** Auto Repair now reliably skips Automaton Oils above your current level. Required levels are built in (Oil 15, +1 30, +2 50, +3 80) and your level is the lower of the player and party readings, so a level sync is respected. `/puphq debug` prints both readings.
- **No more stuck Repair loop:** if an oil won't go on in the Ammo slot, PUPHQ now gives up after 4 tries (3 seconds apart), releases the Ammo lock on the 3rd, and pauses Auto Repair for 30 seconds, so Deploy and Maneuvers keep working.
