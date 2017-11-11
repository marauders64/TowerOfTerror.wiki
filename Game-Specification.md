# Introduction
You've been wandering aimlessly in the vast, untamed wilderness for the last 24 hours. You've run out of food and water, and all you have is the heavy stick you left your house with. It looks like this is the end.  

Suddenly, in the distance, you see a tall tower with lit torches and an open door. You shamble over, hoping to finally find shelter from the elements. Inside, however, you find that a horde of enemies stands between you and the banquet hall.

Welcome to Tower of Terror, a fast-paced survival game designed to test your wits and reflexes. On each level of the deadly dungeon, you must fight through a group of enemies who are angry that someone has invaded their lair. Only by clearing every floor can you draw closer to the banquet hall. Escape is not an option. You must fight for your food...

or die trying.

# Controls
* Player choice of arrow or WASD keys: player moves up, left, down, or right (stop-motion until animation is implemented)
* Space: player swings stick
* Mouse click: Use Items in inventory (advanced)
* Item acquisition is automatic--if an item is dropped after a kill, it appears in the Player's inventory

# Scoring
* 100 points per Enemy killed
* 50 points per Enemy pushed off ledge
* Additional points added to total score for each point of Health remaining (perhaps with a multiplier) at the end of each Level

# Difficulty Levels
* Easy: player starts with full Health
* Medium: player starts with 80% Health
* Difficult: player starts with 60% Health

# Cheat Mode
## Features
All damage is canceled: the player cannot lose health.
In return, the score is set to 0, and the game will not save.

## Activating Cheat Mode
* Hidden mode
* Toggle cheat mode by pressing the 'C' key on the Title Screen.

# AI
* Will respond to Player moves in a stop-motion fashion until we are able to implement animation
* Enemies on 1st floor: pure random wandering.
* As we are able: 
     1. Enemies on 2nd floor: random wandering until Player comes within 150 pixels, which will trigger Targeting behavior
     2. Enemies on 3rd floor: random wandering unless Player comes within the Enemy's line of vision, triggering Targeting behavior
     3. Boss: attack and retreat behavior, and an increase of speed after each successful hit by Player

# Sketch
ToT Game Screen Concept:
[ToT Game Screen Concept:](https://github.com/marauders64/TowerOfTerror/blob/master/Hub/ToT.gamescreen.jpg)

ToT Title Screen Concept:
![ToT Title Screen](https://github.com/marauders64/TowerOfTerror/blob/master/ToT.titlescreen.jpg)

# Features
## C-level
* Title Screen
* About Screen
* Help Screen
* Scoring
* Difficulty
* Autosave
* Cheat Mode
* High Scores
## B-level
* Sounds
* Levels
* Save Button
## A-level
* Powerups
* Final level = Boss Battle
* Character Choice
## EC
* Weapon Variety
* Networking

# Technical Aspects
This project will run on Windows 10 Desktops. It uses WPF to construct a GUI for the game. The title screen will have buttons to start a New Game, load a game state from a file, and view a brief tutorial (Help) and programmer credits (About).