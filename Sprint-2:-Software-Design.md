A common design pattern used throughout this assignment is the observer pattern. The reason being is because many of our components are very interconnected, so it made sense to us to use the factory pattern.

Out of the SOLID principles, the two we used the most were the SRP and ISP principle.

# Ervin Colston

## US3

Pattern used: Observer
S -> The class that contains the Joker functionality only deals with operations on cards and nothing else.
O -> To add the Joker class to the program, the original card class was not modified in any way, instead it was extended.

## US6

Pattern Used: Observer
S -> The two database classes are completely separate.  One class deals with the basic database operations, while another class deals with a specific operation concerning databases.
O -> The two classes were designed in such a way as to encourage further extension if needed.

# Christine Thomas

## All User Stories

Pattern Used: Singleton.
My entire game is accessed through a single instance of the MenuSystem class.
S -> MenuSystem, SenpagaFileOps, ArrayListOps, and MemorizeWordsGame are all separate classes that do one thing.
O -> ArrayListOps extends SenpagaFileOps. Instead of adding my functions that handle ArrayList manipulation to the SenpagaFileOps class, I extended it.

# Logan Jackson

## All User Stories

Pattern Used: Observer.
S -> Options, MemorizeNames, and UserValidation are classes which each do their own thing.
O -> UserValidation is open for extension, but closed for modification. The file is open to add new features if needed in the future.

# Calvin Brooks

## US24

Pattern used: Observer
S -> The class that only the functionality to clear the screen and nothing else.

## US21

Pattern Used: DAO
S -> One class is used only for creating object to store data retrieved from the DAO layed. The other is used to communicate with the database. The DAO class implements an interface which define the standard operations.
O -> The two classes were designed in such a way as to encourage further extension if needed.