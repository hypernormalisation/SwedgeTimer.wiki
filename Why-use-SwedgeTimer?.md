# Why use SwedgeTimer?

Prior to SwedgeTimer, most ret paladins in BCC typically used WeakAura-based swing timer bars.
Moving to SwedgeTimer offers some advantages for the player in both PvE and PvP scenarios.

## Accurate in Retribution edge cases

Traditional WeakAura swing timers do not recognise that the player's swing timer is reset by many of our own abilities.
The most notable of these is Repentance, a crucial ability in PvP play.
Using a WeakAura bar, players must guess when a swing is up after casting Repentence, impacting the player's ability to promptly re-open with a twist following a cast.

SwedgeTimer correctly resets the paladin's swing timer upon any relevant ability cast. These are specifically:
- Repentance
- Holy Wrath
- Hammer of Justice
- Holy Light
- Flash of Light
- Turn Evil/Undead

SwedgeTimer also understands that if a player is channeling a cast when the swing timer reaches zero, but then the ability is cancelled, the player's swing timer is still reset at the point of the cast starting.