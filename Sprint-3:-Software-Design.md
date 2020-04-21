# Christine Thomas

## All User Stories

Pattern Used: Singleton.
My entire game is accessed through a single instance of the MenuSystem class.
S -> MemorizeWordsGame is a separate class that does one thing; deals with getting everything ready to start the game.
O -> ArrayListOps extends SenpagaFileOps. Instead of adding my functions that handle ArrayList manipulation to the SenpagaFileOps class, I extended it. 

# Logan Jackson

## All User Stories

Pattern Used: Observer.
S -> Leaderboards is a class which does their it's own thing.
O -> Leaderboards class is open for extension, but closed for modification. The file is open to add new features if needed in the future.

# Calvin Brooks

## US23

Pattern used: DAO/Factory
S -> The functions used only do one thing. The Save function only saves the user's score. The showTrainingSession function only displays the training session
O -> One class is used only for creating object to store data retrieved from the DAO layer. The other is used to communicate with the database. The DAO class implements an interface which define the standard operations. The two classes were designed in such a way as to encourage further extension if needed.

## US22

Pattern Used: DAO/Factory
S -> The functions used only do one thing. The Save function only saves the user's score. The showTrainingSession function only displays the training session.
O -> One class is used only for creating object to store data retrieved from the DAO layer. The other is used to communicate with the database. The DAO class implements an interface which define the standard operations. The two classes were designed in such a way as to encourage further extension if needed.

# Ervin Colston

## US2

Pattern used: Observer
S -> The class that contains the randomize and choose packs functionality only deals with operations on cards and nothing else.
O -> The following functionalities were added through extension, not modification.

## US6

Pattern Used: Observer
S -> The update leaderboards function is completely separate from all other methods.  One class deals with all the basic database operations.
O -> The two classes were designed in such a way as to encourage further extension if needed.