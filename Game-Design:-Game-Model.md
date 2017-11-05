#UML Design
goes here

# Abstract Classes and Interfaces
## Entity
The Entity class is an abstract class that stores general position/health information for all living beings. This includes the character and enemies on the screen.

Instance variables include:
* Not done

Properties for each entity include:
* Id - unique integer identifier for a list of entities
* Image - a string referring to the Image that an entity currently looks like
* Position - a point containing the X and Y values corresponding to an entity's location on the Canvas
* Health - an integer showing how much hit points each entity has
* Life - a boolean field showing whether the entity is Alive (true) or Dead (false)
* Power - an integer showing the power level of the entity
* Defense - an integer showing the defense level of the entity

Methods include:
* Not done

## Serializable
asdf


# Classes
## Level
Contains information for each "floor"

## Character
Inherits from Entity. Contains all information for the player-controlled character.

## Enemy
Inherits from Entity. Contains all information for the automated enemies of a level.

## Item
* Contains all information for power-ups

## High Score
asdf

## Game Controller
asdf





# Stuff from the separate Classes and Methods page
## Model Methods
* Attack [Entity]
* block/dodge (A-level or Bonus) [Entity]
* Take_Damage [Entity]
* Move [Entity]
* Monster_Attack (B/A level) [Game_Controller]
* Power-up_Thing (A Level) [Item]
* Is_Defeated [Entity]
* Calculate_Score [Game_Controller]

