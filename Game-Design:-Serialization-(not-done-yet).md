# To Do List
* Each object should convert its current data into a format that can be written to AND read from a file whenever its Serialize/Deserialize methods are called. The file manipulation does not occur here.
* Also, include links to the relevant source code files in the ToT repo.
* If additional help is needed, see 4.3.1.3.2 of the sample Game Specification Document.

# Save Plan
* Player clicks button and supplies a filename and path
* btnSave_Click(...) calls gamecontroller's Save() method
* Gamecontroller creates a new file
* Gamecontroller executes its own Serialize() method
* Gamecontroller loops through all objects on the current Level
     1. Calls own Serialize() method
     2. Create a new file with FileAttribute.ReadOnly (see C# docs)
     3. Write object's name/kind (like a "header" of sorts) and add comma
     4. Write each attribute to file, separating by a comma
     5. Loop through all objects in game starting with Level, calling local Serialize until all objects have been saved

# Load Plan
* Player clicks Load Game option on Title Screen and chooses saved file (triggering Load flag)
* Gamecontroller fetches specified file
* Gamecontroller reads to next comma to collect "header" information
* Gamecontroller reads to next comma and sticks that value into a list until the next header is reached
* Gamecontroller loops through all objects calling Deserialize() with the individual Lists as params

# Links to Source Code
* [ISerializable interface](https://github.com/marauders64/TowerOfTerror/blob/master/Model/Serializable.cs)
* [Character](https://github.com/marauders64/TowerOfTerror/blob/master/Model/Character.cs)
* [Enemy](https://github.com/marauders64/TowerOfTerror/blob/master/Model/Enemy.cs)
* [Entity (abstract class)](https://github.com/marauders64/TowerOfTerror/blob/master/Model/Entity.cs)
* [GameController](https://github.com/marauders64/TowerOfTerror/blob/master/Model/GameController.cs)
* [Item](https://github.com/marauders64/TowerOfTerror/blob/master/Model/Item.cs)
* [Level](https://github.com/marauders64/TowerOfTerror/blob/master/Model/Level.cs)
* 