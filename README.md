# Two Player Fighter Game

A local two-player 3D fighting game built with Unity. A Swordsman and a Hammer Warrior face off in an arena on the same keyboard. Land hits, grab potions, and bring your opponent's health to zero to win the round.

## Gameplay Video

https://github.com/user-attachments/assets/77c4c996-ea59-4c86-8afc-a50a13001837

## Game Overview

Two fighters share one screen and one keyboard. The Swordsman is faster and hits twice per attack, while the Hammer Warrior has more health and hits harder but slower. Health potions and berserk potions randomly appear in the arena, so it pays to keep moving. When one fighter goes down, the round counter increases and the arena resets.

## Features

- **Two-player local multiplayer** – Both players use the same keyboard with separate controls
- **Two different fighters** – Swordsman (500 health, 25 damage) and Hammer Warrior (700 health, 50 damage)
- **Animated combat** – Idle, walking and attack animations controlled by an Animator
- **Dynamic camera** – A camera that follows both fighters and keeps them in frame
- **Health bars** – Slider-based health bars and name labels for each player
- **Round system** – The round counter increases when a fighter is defeated, and the arena restarts
- **Health potions** – Restore health up to the fighter's maximum
- **Berserk potions** – Double a fighter's damage for ten seconds
- **Random potion spawning** – New potions appear at random positions every few seconds
- **Music playlist** – Random background tracks that change when one finishes
- **Controller-ready inputs** – Custom Input Manager axes make gamepad support possible

## Controls

| Action        | Player 1 (Swordsman) | Player 2 (Hammer Warrior) |
|---------------|----------------------|---------------------------|
| Move          | W A S D              | Arrow keys                |
| Attack        | Q                    | Space                     |
