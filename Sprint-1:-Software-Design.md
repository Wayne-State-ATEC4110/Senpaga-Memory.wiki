# Class Diagram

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


