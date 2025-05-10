## Overview
This page outlines the core systems that make up the gameplay of Stealth FPS Core. The purpose is to give a high-level understanding of how the internal game mechanics work, including player controls, enemy behaviour, environment interaction, and stealth systems like visibility and noise.

## Game Loops

The **main gameplay loop** is simple:
1. The player spawns into the level.
2. They navigate through the map while avoiding or disabling patrolling enemies.
3. The goal is to reach the end of the level.
 
![architecture-Core Game Loop](https://github.com/user-attachments/assets/87da4019-7675-403b-8272-f35ee7e131d9)
<br/>

The **secondary game loop** flow chart is presented below.
<br/><br/>
<img src="https://github.com/user-attachments/assets/7e5ce34c-d4c6-465b-8798-90927438c1d6" alt="Secondary Game Loop" width="80%" />

## Environment

* The map is open-ended, with multiple paths and areas to explore.
* Throwable weapons (sticks, stones, grenades) are placed strategically in the environment for the player to pick up.
* Simple obstacles and walls provide cover and stealth features.

## Classes & Objects
### Player
* Can move, crouch, and sprint, and interact with objects (pick up, swap, throw).
* Can carry and throw projectile weapons to cause distractions.
* Generates noise depending on the movement type, which enemies can detect.

### Enemies
* Patrol predefined routes.
* Detect the player based on visibility and noise.
* Deal melee damage if they get close.

### Patrol Nodes
* Invisible waypoints that define enemy movement routes.

### Throwable Weapons
* Sticks: Stuns for a short duration, quiet.
* Stones: Stuns for longer, produces medium level of noise.
* Grenades: Lethal, noisy.

### Obstacles
* Provide cover and block line of sight.
* Affect the player's visibility to enemies.
* Some obstacles completely block line of sight, while others only shorten line of sight.

### UI Elements
* Visibility Eye: Shows if the player is currently visible to enemies.
* HUD: Shows the player's inventory.

### Noise Sphere
* Invisible sphere around objects creating noise.
* Enemies will respond if within range.

## Player Input / Controls

| Action         | Key / Control     | Description                     |
|----------------|-------------------|---------------------------------|
| Look Around    | Mouse Movement    | Move the camera to look around  |
| Walk           | WASD              | Move the player character       |
| Crouch         | Left Ctrl         | Lower the player's stance       |
| Sprint         | Left Shift        | Move faster                     |
| Swap Weapons   | Scroll / 1–3 Keys | Switch between held projectiles |
| Throw          | Left Mouse Button | Throw the selected weapon       |
| Pick Up        | Right Mouse Button| Pick up a nearby projectile     |
| Pause          | Esc               | Pause the game.                 |


## Patrol Routes
* Enemies follow a series of patrol nodes set throughout the map. These are invisible checkpoints that an enemy AI moves between.
* Routes can be simple back-and-forth or more complex looped paths.
* When an enemy collides with the patrol node it is going to, it will look up the next patrol node in that patrol route and set its destination to that.
* If an enemy sees a player or hears noise, it will set its destination to the player or source of noise. If it can't see the player after having reached the source of the noise, it will continue walking towards its next patrol node.
* If an enemy is chasing the player, it will remember the last position they saw the player at. If the player has left their vision, they would go to that last position. If after going there they still don't see or hear the player, they will continue walking to their next patrol node.


## Visibility and Noise
### Visibility
* Determined by line-of-sight and how obscured the player is by obstacles.
* Represented on-screen with a "Visibility Eye" UI element that based on how visible the player is.

## Noise
* Every action (walking, sprinting, throwing) produces certain levels of noise.
* Noise expands in a sphere around the player as they move or where a weapon lands.
* Enemies will investigate noise sources depending on whether they are close enough to hear it. 

<img src="https://github.com/user-attachments/assets/9dfadf89-a052-497e-8979-86c06f452bc2" width="40%" />
