# Introduction
You've been wandering aimlessly in the vast, untamed wilderness for the last 24 hours. You've run out of food and water, and all you have is the heavy stick you left your house with. It looks like this is the end.  

Suddenly, in the distance, you see a tall tower with lit torches and an open door. You shamble over, hoping to finally find shelter from the elements. Inside, however, you find that a horde of enemies stands between you and the banquet hall.

Welcome to Tower of Terror, a fast-paced survival game designed to test your wits and reflexes. On each level of the deadly dungeon, you must fight through a group of enemies who are angry that someone has invaded their lair. Only by clearing every floor can you draw closer to the banquet hall. Escape is not an option. You must fight for your food...

or die trying.

# Game Play Details
## Combat
Immediately after pressing "Play Game" and selecting a difficulty, the character will enter the first battle at the bottom of the screen. A number of enemies will appear at random spots. Fight these enemies by walking up to them and attacking them. The enemies can attack the player as well. The player sustains damage if an enemy successfully attacks them or if the player touches the enemy. The player must defeat these enemies without dying (losing all your health) in order to progress. Once a room has been cleared of enemies, the next room will unlock via a portal at the top of the room. Step into the portal to continue to the next level.

## Saving
Autosaving will be implemented early in the game's development. At the end of each level, your game state will save to a file in the project. The game will store the last 2 autosaves. You may choose to load a game at the Title Screen.  
Later phases of the project will include a Save button to the gameplay, allowing the user to save the game state on demand. In this case, he can custom-name the file.

## Scoring
You will receive 100 points for every enemy you kill. Enemies that fall off the map contribute only 50 points. In addition, you will receive 1 point per percent of health you have remaining at the end of the level. This score is saved with the game state at the end of each level.

A separate screen on the Home Menu will store the 5 highest top scores.

## Leveling vs. Difficulties
Each level will have more or stronger enemies than the previous level. The final level will contain a single Boss enemy.  
The easy difficulty will give the player 100% max health. Subsequent difficulty levels will reduce max health by 20%.  
Cheat mode is for developer's (and instructor's) eyes only.


# Sketch
ToT Game Screen Concept:
![Tot Game Screen](https://github.com/marauders64/TowerOfTerror/blob/master/ToT.gamescreen.jpg)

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