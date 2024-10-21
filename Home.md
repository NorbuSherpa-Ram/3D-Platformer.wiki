# 3D platformer 

## Introduction 
This document outlines the technical implementation and features used in the development of a 3D platformer game prototype. The game involves the player collecting coins, navigating platforms, and using advanced movement abilities such as dashing, sliding, wall-running, and wall-jumping. This project leverages several key features of Unity to ensure optimized performance, user feedback, and modular system design.

#  Gameplay Mechanics

## Player Movement
Basic Controls: The player can move using the WASD keys.
* W: Move forward
* A: Move left
* S: Move backward
* D: Move right

* Jumping: The player can jump using the Spacebar key. Jumping can be combined with other mechanics, like wall-running and wall-jumping.
* Dashing: Pressing F allows the player to dash forward. The dash can be used to quickly avoid obstacles or reach distant platforms.
* Sliding: Pressing C triggers a slide action. The player can slide under obstacles or while moving downhill for extra speed.
* Wall-Running: The player can wall-run by jumping onto a wall. Wall-running does not require holding additional keys; the player simply touches the wall while in mid-air to initiate the run.
* Wall-Jumping: After wall-running, the player can jump off the wall to reach higher platforms or avoid falling.

## Objective: Collect Coins
Coins: Scattered throughout each level, the player's main goal is to collect as many coins as possible. Coins are placed in strategic locations, encouraging the player to explore the level fully and use their movement abilities.
Score: Each coin collected contributes to the player’s overall score for the level.

## Controls

Basic Movement:
* WASD: Move character
* Spacebar: Jump
* F: Dash
* C: Slide
* Mouse Movement: Control camera direction