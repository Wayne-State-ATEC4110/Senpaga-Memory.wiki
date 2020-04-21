# Software Architecture Design

## Software Architecture Diagram

![](https://github.com/Wayne-State-ATEC4110/Senpaga-Memory/blob/master/Wiki%20Pics/Pipe%20Sprint%203.png)

## Activity Diagram

![](https://github.com/Wayne-State-ATEC4110/Senpaga-Memory/blob/master/Wiki%20Pics/Sprint%203%20Activity%20Diagram.png)

## Use Case Diagram

![](https://github.com/Wayne-State-ATEC4110/Senpaga-Memory/blob/master/Wiki%20Pics/Sprint%203%20Use%20Case%20Diagram.jpg)

# Components

## Databases/Text Files

These physical systems store all of the data that the system uses.  Sqlite databases, MySql databases, and text files are used to store data in Senpaga Memory.
* User Defined Names Text File
* Default Names Text File
* Leaderboards text file
* User Defined Words Text File
* Default Words Text File
* Foreign Words Text File
* Training Sessions MySql
* Usernames Sqlite

## Data Drivers

These include all of the other files that interface with the data in order to read and write to the different databases contained in the system.

* Cards Class
* Database Connection Class
* Managing User Class
* User Master DAO Class
* Leaderboards Class

## Data Providers

These include functionalities that display data that is pertinent to the user.

* Stopwatch
* Correctness Checker
* Scorekeeper
* Add/Delete User
* Switch User
* Show Leaderboards

## Menu System

These systems allow the user to navigate the program

* Game Mode Menu
* Word Management Menu
* File Select Menu
* Difficulty Menu
* Options List
* Show Leaderboards
* Show Training Sessions

# Architecture style

Senpaga Memory uses a Pipe-And-Filter architecture due to how interwoven many of our classes are with each other.  Only one type of data transformation is done in each step, which is characteristic of the Pipe-And-Filter style.  This style of architecture has consistently been the easiest to debug.
A possible disadvantage to using this style is the large overhead that may result from so many computations.

# Alternate architecture style

## Master-Slave

If we decided that are program should have a more asymmetric communication style, then this architecture would be best. 
Since our program doesn't run that way, however, we will not make use of this pattern.

## Layered Architecture

Since our system has many sub-systems, we could easily convert our project to a Layered Architecture style. Another reason why this architecture style would have been great for us is because it supports an incremental development style.  This style is also the easiest to comprehend and decompose.

# Code Review

* Ervin Colston - https://github.com/Wayne-State-ATEC4110/Senpaga-Memory/pull/141
* Calvin Brooks - https://github.com/Wayne-State-ATEC4110/Senpaga-Memory/pull/150
  - https://github.com/Wayne-State-ATEC4110/Senpaga-Memory/pull/141


