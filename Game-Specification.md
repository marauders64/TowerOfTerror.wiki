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