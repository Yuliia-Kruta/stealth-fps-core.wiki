## Project Background
<b>Stealth FPS Core</b> is a stealth-based first-person shooter template game developed in Unity. It is aimed at an audience of FPS game fans aged 14-35, ranging from casual players to game development students who want a spin on the classic format.<br/><br/>

Unlike traditional FPS experiences, in this game, the player is more vulnerable. Equipped with limited and less lethal weapons, players are encouraged to think strategically and plan their encounters more carefully. A "shoot on sight" approach may no longer be the best option.<br/><br/>

This project is to be developed for our client [Daniell](Home#client).<br/>
The technical specification document will be delivered by the <b>4th of May 2025</b> and discussed later with the client.<br/>
The handover date for the project is the <b>1st of June 2025</b>.

## Brief
The client is looking for a template FPS game with stealth elements.
- Players should find themselves being more strategic for a typical FPS.
- Only the base functions need to be polished.
- Doom, Halo 1-2, Quake, or Duke Nukem-style FPS.
- The gameplay should be semi-fast paced, balancing the usual fast-paced action FPS with slower-paced stealth mechanics.

## Development Environment
The development environment for the project includes the following tools and platforms:

- Game engine:
  - Unity 2022.1.21f1.

- Programming language:
  - The game will be implemented using C#.

- Code editors:
  - Visual Studio.
  - JetBrains Rider.

- Version control & Documentation:
  - GitHub repository for storing the code and managing version control.
  - GitHub Wiki for hosting the technical specification document.
  - Trello to keep track of completed tasks.


- Communication channels:
  - Discord for internal team communication.
  - Google Docs for sharing notes and ideas.
  - Email for communication with the client.

## Client Specifications
Based on the communication with the client, the following core requirements and expectations have been identified:

### Requirements
- The game's base mechanics should be completed by 1st June 2025.
- Base mechanics include:
  -  Basic enemy AI with patrol movement.
  -  Player's different movement states and actions.
  -  Projectile-based weapon system.
- The template game must be modular to allow for future modifications and extensions.
- The player should receive visual feedback when actions are performed or game conditions change.


### Expectations
- The project will be delivered on time.
- The template game will function according to design specifications.
- Implementation of the code will not inhibit the client from adding their own weapons and boosts.
- Client will be kept up to date with the project's progress and notified of any major changes or issues.
- Visual game design can remain basic, provided that all objects and elements are easily recognisable.

### Assumptions
- The game is designed for single-player mode.
- The client will later update the game's visuals and audio assets to suit their preferences.
- The project will maintain a reasonable file size, ensuring compatibility with different computer configurations.


## Project Scope

| **In Scope** | **If Time Permits** | **Out of Scope** |
|--------------|---------------------|------------------|
| Basic FPS player controller with walking, sprinting, crouching | Menu interface | Advanced AI behaviours (e.g., coordination between enemies) |
| Three types of throwable projectile weapons: sticks, stones, and grenades | Adding firing-based weapons (e.g., guns) | Different types of enemies and enemy weapons |
| Weapon management: player can pick up, swap, and throw weapons | Implementing speed and health power-ups | Enhanced visual design of objects (beyond placeholder primitives) |
| Simple projectile system that stuns enemies on impact |  | Full audio design (beyond placeholder sounds) |
| Enemy patrol system using predefined, customisable routes |  | Complex environmental interaction (e.g., hiding inside objects) |
| Core stealth mechanics: enemies detect player based on visibility or noise levels |  |  |
| Visual feedback when the player is detected (UI effect or debug log) |  |  |
| Enemies deal melee damage when they approach the player |  |  |
| Basic player health system |  |  |
| Heads-Up Display (HUD) showing player's weapon inventory |  |  |
| Use of primitive but recognisable placeholder shapes for game objects |  |  |


## Project Risk Management 
Identifying the risks and constraints that may affect the project's progress and how we plan to manage them.

### Constraints
* Skill level and expertise vary between team members.
* Small team size (3 members). 
* Personal or work-related prior commitments.
* Project is to be developed exclusively with C# within the Unity Game Engine.
* Time constraint: project is to be delivered within a month.

### Risks
* Encountering minor bugs while coding, which would slightly delay the progress.
* Encountering major bugs causing progress to come to a standstill until resolved.
* Team members falling ill and unable to complete their tasks.
* Certain aspects of the project proving to be harder and more time-consuming to implement than expected.
* Issues with Git - failure to fetch from origin or team member's commits overlapping - may result in lost work.
* Miscommunication regarding task ownership, resulting in wasted time.
* Equipment failure causing data loss, or inability to continue development.

### Mitigation 
* Commit & push updates regularly.
* Commit summaries should be detailed.
* Fetch from origin before beginning work on a task.
* Allocate time to work on the project.
* Focus on getting the base game to a working state first.
* Assign tasks based on team members' expertise. 
* Delegate tasks when stuck or unable to work on them. 
* Weekly meetings to assess the project's progress.
* Team members to stay in regular contact.

## Project Schedule

| **Phase**                        | **Start Date** | **End Date**   | **Deliverables / Milestones**                                                                 |
|----------------------------------|----------------|----------------|-----------------------------------------------------------------------------------------------|
| **Team formation & Initial setup** | 26/03/2025     | 30/03/2025     | - Team formed<br>- Tools and communication channels established                               |
| **Planning & Research**         | 31/03/2025     | 06/04/2025     | - Early concept discussion<br>- Research on stealth and FPS mechanics       |
| **Technical Specification Document Drafting** | 07/04/2025     | 29/04/2025     | - Project Proposal drafted outlined<br>- Architecture options discussed<br>- Game Loops and Architecture Diagram created    |
| **Finalising & Submitting Technical Specification Document** | 29/04/2025     | 04/05/2025     | - Technical specification document completed and submitted                                             |
| **Development of core functions**     | 05/05/2025     | 18/05/2025     | - Player controller<br>- Enemy patrol AI<br>- Core stealth and weapon mechanics           |
| **Development of visual/audio features, UI & Testing**| 19/05/2025     | 29/05/2025     | - HUD implementation<br>- Visual/audio feedback<br>- Internal testing and debugging<br>- Implementation of additional discussed features if time permits           |
| **Final polish & Packaging**    | 29/05/2025     | 31/05/2025     | - Code cleanup<br>- Prepare for handover                                      |
| **Project handover**            | 01/06/2025     | 01/06/2025     | - Final build and documentation delivered to the client                                       |
