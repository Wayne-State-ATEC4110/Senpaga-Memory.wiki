# Section#1 - Software architecture diagram



# Section#2 - Components

**Class Main**-> Functions like the Main in any program.  From this file, all of the other classes are accessed.

**Class Cards**-> Holds the main meat of the Cards Mode functionality.  Functionality includes: a card randomizer, customization code, and a code that ends the memorization mode. Has an array that stores all of the cards.  

**Class Correct**-> One of the most complex classes done in this sprint.  This class is responsible for correcting each memorization mode.  Contains writers to write inputs and correct answers to a text file.  Readers are included in this class so that answers can later be compared.  The last function in this class is a clear method that clears out variables and text files for future use.

**Class Stopwatch**-> Records time for future recordkeeping.  The only real function this program does is record the memorization time.

**Class Scorekeeping**-> Responsible for scoring the user.  Has the simple functionality of scoring the user differently for different memorization modes.

**Class UI**->Responsible for the UI of the cards.  Uses a card object to randomize the packs and a file writer to record the true order of each of the card packs.

**Class Options**-> Functions as a menu system for the program. This class links all of the program together with all the options available for the user to access.

**Class MemorizeNames**-> Another one of the complex classes in this sprint. This class controls mostly everything for the name memorization mode. Names are stored in an array from a file and random names are picked from the created array.

# Section#3 - Use case diagram

![](https://github.com/Wayne-State-ATEC4110/Senpaga-Memory/blob/master/Sprint%201%20Use%20Case%20Diagram.png)

# Section#4 - Architecture style

# Section#5 - Alternate architecture style