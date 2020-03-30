# Section#1 - Software architecture diagram

![](https://github.com/Wayne-State-ATEC4110/Senpaga-Memory/blob/master/pipe.jpg)

![](https://github.com/Wayne-State-ATEC4110/Senpaga-Memory/blob/master/RandomWordMemoryGame.png)

![](https://github.com/Wayne-State-ATEC4110/Senpaga-Memory/blob/master/RandomNameMemoryGame.png)

![](https://github.com/Wayne-State-ATEC4110/Senpaga-Memory/blob/master/Sprint%202%20Sequence%20Diagram.jpg)

# Section#2 - Components

## Databases

These physical systems store all of the data that the system uses.  Sqlite databases and text files are used to store data in Senpaga Memory.

## Data Drivers

These include all of the other files that interface with the data in order to read and write to the different databases contained in the system.

* Cards Class
* Database Connection Class
* Managing User Class
* User Master DAO Class

## Data Providers

These include functionalities that display data that is pertinent to the user.

* Stopwatch
* Correctness Checker
* Scorekeeper

## Text Files

These physical systems store data the user enters. 

* User Defined Names Text File
* Default Names Text File
* User Defined Words Text File
* Default Words Text File
* Foreign Words Text File

## Menu System

These systems allow the user to navigate the games.

* Game Mode Menu
* Word Management Menu
* File Select Menu
* Difficulty Menu

# Section#3 - Use case diagram

![](https://github.com/Wayne-State-ATEC4110/Senpaga-Memory/blob/master/Sprint%202%20Use%20Case%20Diagram.jpg)

# Section#4 - Architecture style

Senpaga Memory uses a Pipe-And-Filter architecture due to how interwoven many of our classes are with each other.  Data is also sequentially transferred from one class to another seamlessly in our program, which is a hallmark of the Pipe-And-Filter style.  From personal experience, it seems like this architectural style is the easiest for us to debug and extend. 
A possible disadvantage to using this style is the fact that we will have to make our data-structures more uniform from class-to-class.

# Section#5 - Alternate architecture style

## Master-Slave

If we decided to base our system more heavily around databases, this architecture would be the best.  Unfortunately, since our program seems to not be using as much database functions as we once thought, this architecture would hinder us more than help us.  Also, our project is a bit hard to decompose, which makes using this architectural pattern not a good choice.

## Model-View-Controller

Since our system is largely driven through the use of user interfaces, the Model-View-Controller architecture would have been another great style for us to emulate.  Another reason why this architecture style would have been great for us is because our system can communicate with the data in a multitude of ways.  Despite these advantages, a downside of using this architecture style is the complex code that often follows it.