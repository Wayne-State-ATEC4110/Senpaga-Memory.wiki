# Class Diagram

# Desgin Patterns

A common design pattern used throughout this assignment is the observer pattern.  The reason being is because many of our components are very interconnected, so it made sense to us to use the factory pattern.

## Ervin Colston

Correct |
--------- |
-userAttempt : File
-systemAttempt : File
-correctNumber : int
-ua : List<String>
-sa : List<String> |
+input(packNumber : int, cardNumber : int) : void
+readFromFile() : void
+compare() : void
+clear() : void

Cards |
--------- |
-cards : String[]
-packNumber : int
-jokerBool : boolean
-row : int
-column : int
-satisfaction : boolean
-cardNumber : int
-sc : Scanner
+randomize() : void
+customization() : void
+end() : void

Stopwatch |
--------- |
-begin : long
-seconds : double
The rest of the methods are get/set methods

Scorekeeping |
--------- |
-score : int
The rest of the methods are get/set methods

UI |
--------- |
-uiUser : Cards
-collect : Correct
+cardView(column : int) : void

## Christine Thomas

![](https://github.com/Wayne-State-ATEC4110/Senpaga-Memory/blob/master/RandomWordMemoryGame.png)

