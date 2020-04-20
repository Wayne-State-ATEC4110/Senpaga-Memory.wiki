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