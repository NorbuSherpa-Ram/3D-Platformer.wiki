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

* Sprinting: The player can Sprint by pressing left-shift key while while walking.
* Jumping: The player can jump using the Spacebar key. Jumping can be combined with other mechanics, like wall-running and wall-jumping.
* Dashing: Pressing F allows the player to dash forward. The dash can be used to quickly avoid obstacles or reach distant platforms.
* Sliding: Pressing C triggers a slide action. The player can slide under obstacles or while moving downhill for extra speed.
* Wall-Running: The player can wall-run by jumping onto a wall and holding the forward input (W key). The wall-run is initiated when the player touches the wall mid-air and continues as long as the forward key is pressed and the player has momentum and not grounded.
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


# Tools and Techniques Used

## 1. Occlusion Culling
Occlusion culling was implemented to optimize rendering performance. By ensuring that objects not visible to the camera (e.g., behind walls) are not rendered, the game maintains a smooth frame rate even in complex scenes.
Benefit: This significantly reduces the rendering load, especially in larger levels with multiple platforms and objects.

## 2. Camera Shake
Camera shake was added to enhance feedback for certain actions, such as dashing or landing from a high jump. A subtle shake effect helps immerse the player and makes actions feel more impactful.
Implementation: A custom script was used to apply camera shake dynamically based on specific game events.
Benefit: Improves the tactile feel of movement and interaction, adding weight to the player’s actions.

## 3. Postprocessing and Particles for Feedback
Distortion effects were implemented to provide visual feedback during special actions like dashing or wall-running. This creates a dynamic, stylized visual effect that emphasizes speed and motion.
Implementation: Post-processing effects in Unity were used to apply distortion during fast-paced actions.
Benefit: Enhances player feedback, making the game more visually engaging and helping the player feel the impact of their actions.

## 4. Hierarchical State Machine
The player’s movement and abilities (walking, jumping, dashing, sliding, wall-running, wall-jumping) were managed through a state machine. This modular approach allowed for clean transitions between different states and made it easier to scale and maintain the code.
Benefit: Ensures smooth transitions between player actions and improves code organization and maintainability.

## 5. Event System for UI
A Unity event-driven system was used for managing UI interactions, such as updating the coin counter or triggering notifications. By using events, the UI system was decoupled from the gameplay logic, making the code more flexible and reusable.
Benefit: Streamlines UI updates and ensures the user interface responds efficiently to game state changes without direct dependencies on gameplay scripts.

# Assets Used

## 1. Mixamo (Animations)
 Used Mixamo to implement character animations such as running, jumping, dashing, sliding, and other movement-related actions.
Benefit: Streamlined the animation process by utilizing high-quality pre-made animations, allowing for faster prototyping and iteration.

## 2. DoTween (Animation and Delay Call)
Description: DoTween was used for smooth animation transitions and to handle delays in various game actions.
Animation: Simplified the handling of camera movements, UI animations, and in-game object animations.
DelayCall: Used to execute actions after a delay, such as initiating cooldowns after dashes or timed events.
Benefit: Optimized animation management, making it easy to script dynamic movement, camera effects, and time-based events.

## 3. MoreMountains Feel (Feedback)
Description: Integrated MoreMountains Feel to handle various types of player feedback, including camera shake, vibrations, and other effects triggered by in-game actions like jumping or collecting coins.
Benefit: Enhanced the game’s responsiveness and feedback loop, providing players with a more immersive experience through subtle visual and tactile cues.
