![ToTModel](https://github.com/marauders64/TowerOfTerror/blob/master/ToTModel.png)

# Enumerations, Abstract Classes, and Interfaces
## Enum: Life
Life contains three values:
* Alive - an entity is Alive if their health > 0
* Dead - an entity is Dead if their health <= 0 (allowing for overkill damage)
* Falling - an entity is Falling if they are Alive but their position has gone outside the Canvas (or in a gap within the Canvas)

## Enum: Type
Type contains two values:
* Character - the entity is type character
* Enemy - the entity is type enemy

## Enum: PowerUp
Item contains three values:
* AtkBuff - the item will amplify the character's attack
* DefBuff - the item will amplify the character's defense
* Heal - the item will restore some of the character's health

## Entity
The Entity class is an abstract class that stores general position/health information for all living beings. This includes the character and enemies on the screen.

Properties for each entity include:
* Image - a string referring to the Image that an entity currently looks like
* Position - a point containing the X and Y values corresponding to an entity's location on the Canvas
* Health - an integer showing how much hit points each entity has
* Status - returns the Life status of an entity
* Power - an integer showing the power level of the entity
* Defense - an integer showing the defense level of the entity

Methods include:
* Attack - has each entity perform its attack and registers damage done, if applicable
* IsDead - returns whether or not the entity's Status is Dead
* IsFalling - returns whether or not the entity's Status is Falling
* GetKind - returns a string matching the entity's type

## Serializable
To be implemented within Entity and Enemy
* Serialize: convert each Property value to a string and stick them all in a List for GameController to manipulate
* Deserialize: get List of saved data (accept as parameter) and assign each Property its saved value

# Classes
## Level
Contains information for each "floor"

## Character
Inherits from Entity. Contains all information for the player-controlled character.

Instance variables/properties for Character include:
* Inventory - a list of items the character has won. Can be used by the UseItem method
* Name - stores a user-provided name for the character, or "McCoy" if no name is provided.

Methods unique to Character include:
* UseItem - applies to the user the effects of the given item (once the item feature is enabled)

## Enemy
Inherits from Entity. Contains all information for the automated enemies of a level.

Instance variables/properties unique to Enemy include:
* id - a static number that will be incremented every time an enemy is created
* Id - provides an id to each Enemy by receiving the static id number.

## Item
Contains all information for power-ups.

Instance variables/properties for Item include:
* index - a static number that will be incremented every time an item is created
* Index - provides an index for each item by receiving the static index number
* Factor - a multiplier to be used in determining the effectiveness of an item
* Type - returns the PowerUp type of each item

## High Scores
Contains the information to add high scores and get the high scores.

Instance Variables for the HighScores class are as follows:
* Scores - a list of string indexes that holds the name and score of the high scores
* reader - a StreamReader to read the file the high scores are stored on
* writer - a StreamWriter to write to the file the high scores are stored on
* LeaderBoard - the HighScores singleton instance

Methods for the HighScores class are:
* HighScores - the constructor
* AddHighScore - adds high scores to Scores and the file 
* GetHighScores - gets high scores from the file

## Game Controller
asdf