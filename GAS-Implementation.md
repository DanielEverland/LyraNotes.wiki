# Abilities

# Game Phases
Phases (Warmup, Playing, PostGame, etc.) are implemented using `GameplayAbility` where each phase is identified using a unique `GameplayTag` (`ShooterGame.GamePhase.PostGame`).

These GAs are applied to the `AbilitySystemComponent` that is attached to `GameState`

Phases are applied using `ULyraGamePhaseSubsystem`

![image](https://user-images.githubusercontent.com/5272590/167809187-1487fdf1-9c37-4fdb-bf74-c9f40585ed4c.png)
