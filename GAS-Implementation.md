# AbilitySet

In Lyra, items can be comprised of several GAs, GEs and Attributes. `AbilitySet` will automatically apply all of these when granting an item and remove them when the set is removed

# Abilities
Abilities are defined entirely using assets and do not contain any custom blueprint code.

## Item Definition (ID_)
Definitions specify behaviour for a given item using an array of `Fragments`. Each `Fragment` contains information about a separate feature the item supports like initial data the item has when picked up (Magazine size, start ammo amount etc.), the reticle widget to use or the definition for the equipment (See below)

## Equipment Definition

Defines which GAs to grant and which actors to represent the item visually

## Weapon Instance (WeaponInstance_)

Since weapons are comprised of several GAs, this class defines a single instance of a given weapons. Calculates spread and stuff like that

# Game Phases
Phases (Warmup, Playing, PostGame, etc.) are implemented using `GameplayAbility` where each phase is identified using a unique `GameplayTag` (`ShooterGame.GamePhase.PostGame`).

These GAs are applied to the `AbilitySystemComponent` that is attached to `GameState`

Phases are applied using `ULyraGamePhaseSubsystem`

![image](https://user-images.githubusercontent.com/5272590/167809187-1487fdf1-9c37-4fdb-bf74-c9f40585ed4c.png)
