# Section#1 - Software architecture diagram

![](https://github.com/Wayne-State-ATEC4110/Senpaga-Memory/blob/master/Sprint%201%20Sequence%20Diagram.png)

# Section#2 - Components


**Class Cards**-> Holds the main meat of the Cards Mode functionality.  Functionality includes: a card randomizer, customization code, and a code that ends the memorization mode. Has an array that stores all of the cards.  

**Class Correct**-> One of the most complex classes done in this sprint.  This class is responsible for correcting each memorization mode.  Contains writers to write inputs and correct answers to a text file.  Readers are included in this class so that answers can later be compared.  The last function in this class is a clear method that clears out variables and text files for future use.

**Class Stopwatch**-> Records time for future recordkeeping.  The only real function this program does is record the memorization time.

**Class Scorekeeping**-> Responsible for scoring the user.  Has the simple functionality of scoring the user differently for different memorization modes.

**Class UI**->Responsible for the UI of the cards.  Uses a card object to randomize the packs and a file writer to record the true order of each of the card packs.

**Class Options**-> Functions as a menu system for the program. This class links all of the program together with all the options available for the user to access.

**Class MemorizeNames**-> Another one of the complex classes in this sprint. This class controls mostly everything for the name memorization mode. Names are stored in an array from a file and random names are picked from the created array.

**Class WordMemorization**-> This class deals with files. There is a method that allows the user to add words to their user word text file and there is a function that reads the three Senpaga word files in any combination into an ArrayList and prints it out. 

**Class UserInterface**-> This class displays a menu of file choice options to the user that will be used in their current game. They can also choose to add words or quit from here.

# Section#3 - Use case diagram

![](https://github.com/Wayne-State-ATEC4110/Senpaga-Memory/blob/master/Sprint%201%20Use%20Case%20Diagram.png)

# Section#4 - Architecture style

## Pipe-And-Filter

Senpaga Memory uses a Pipe-And-Filter architecture due to how interwoven many of our classes are with each other.  Data is also sequentially transferred from one class to another seamlessly in our program, which is a hallmark of the Pipe-And-Filter style.  We also personally believe that this type of architecture will be easier for us to debug.  A possible disadvantage to using this style is the fact that we will have to make our data-structures more uniform from class-to-class.

# Section#5 - Alternate architecture style

## Master-Slave

If we decided to base our system more heavily around databases, this architecture would be the best.  Unfortunately, since our program seems to not be using as much database functions as we once thought, this architecture would hinder us more than help us.  Also, our project is a bit hard to decompose, which makes using this architectural pattern not a good choice.

## Model-View-Controller

Since our system is largely driven through the use of user interfaces, the Model-View-Controller architecture would have been another great style for us to emulate.  Another reason why this architecture style would have been great for us is because our system can communicate with the data in a multitude of ways.  Despite these advantages, a downside of using this architecture style is the complex code that often follows it.