# Why use SwedgeTimer?

Prior to SwedgeTimer, most ret paladins in BCC typically used WeakAura-based swing timer bars.
Moving to SwedgeTimer offers some advantages for the player in both PvE and PvP scenarios.

## Works efficiently and reliably with the post-Zul Aman patch events and triggers

The WeakAuras swing timer is built to rely on the UNIT_ATTACK_SPEED triggers that broke in the Zul Aman patch, and have 
not been fixed.
This can be partially fixed through the use of the [ZA Patch Fixer WA](https://wago.io/JX6qRruId), which when installed modifies other WeakAuras in-place to use the alternate 
While this fixes many haste issues with the swing timer, there do exist edge cases that remain broken, and the fix can cause [taint issues](https://www.townlong-yak.com/taint.log/about).

SwedgeTimer is built from the ground up to use alternate triggers that can still efficiently provide a full description of the player's current state, in ways that automatically account for the limitations of the WoW API.

## Properly resets on ability casts/cancels/interrupts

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

SwedgeTimer also understands that if a player is channeling a cast when the swing timer reaches zero, but then the ability is cancelled, the player's swing timer is still reset as if the player had swung when the timer reached zero.
