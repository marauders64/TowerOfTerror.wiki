# Introduction
You've been wandering aimlessly in the vast, untamed wilderness for the last 24 hours. You've run out of food and water, and all you have is the heavy stick you left your house with. It looks like this is the end.  

Suddenly, in the distance, you see a tall tower with lit torches and an open door. You shamble over, hoping to finally find shelter from the elements. Inside, however, you find that a horde of enemies stands between you and the banquet hall.

Welcome to Tower of Terror, a fast-paced survival game designed to test your wits and reflexes. On each level of the deadly dungeon, you must fight through a group of enemies who are angry that someone has invaded their lair. Only by clearing every floor can you draw closer to the banquet hall. Escape is not an option. You must fight for your food...

or die trying.

# Controls
* Player moves up, left, down, or right using the WASD keys
* Space: player swings stick; if within range of an enemy, the enemy will lose health accordingly
* Item acquisition is automatic--if an item is dropped after a kill, it appears in the Player's inventory
* Click on an item button in the sidebar to use the corresponding item from the player's inventory.

# Scoring
* 50 points are earned for each enemy killed

# Difficulty Levels
* Easy: player starts with full Health
* Medium: player starts with 80% Health
* Difficult: player starts with 60% Health

# Cheat Mode
## Features
All damage is canceled: the player cannot lose health.
In return, the score is set to 0, players cannot use items, and the game will not save.

## Activating Cheat Mode
* Toggle cheat mode by clicking the empty space between "High Scores" and "Enter Name". That empty space is actually a button.
* The game is in Cheat Mode if the "Start Game" button turns yellow (normally it's baby-blue)

# AI
* Enemies move randomly at each tick of the timer.
* As the character gets closer, the enemies begin to move towards the character.
* Final boss always targets the character and is also stronger and tougher to kill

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
* Cheat Mode
* High Scores
## B-level
* Sounds
* Levels
* Save Button
## A-level
* Powerups
* Final level = Boss Battle

# Technical Aspects
This project runs on Windows 10 Desktops. It uses WPF to construct a GUI for the game. The title screen will have buttons to start a New Game, load a game state from a file, and view a brief tutorial (Help) and programmer credits (About).