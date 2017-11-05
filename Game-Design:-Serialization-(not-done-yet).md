# To Do List
* Add a Serializable interface that includes abstract Serialize/Deserialize methods.
* Design a serialization mechanism for each object.
* Each object should convert its current data into a format that can be written to AND read from a file whenever its Serialize/Deserialize methods are called. The file manipulation does not occur here.
* In the GameController, define Load/Save methods that receive a filename and transmits the results of an object's Serialize call to the file and also reads the file's information into an object via Deserialize.
* Remember to write out the Load/Save plan to this document
* Also, include links to the relevant source code files in the ToT repo.
* If additional help is needed, see 4.3.1.3.2 of the sample Game Specification Document.