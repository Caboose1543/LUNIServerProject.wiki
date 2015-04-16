# Getting Started with LUNI Development

Note: This page is being highly worked on by Knightoffaith

LUNI Server is an effort to recreate the ability to play LEGO Universe by creating a server application that would function ideally the same (or very close to) the original when LU was live. The server is created using the C++ programming language in the Visual Studio 2013 development environment. This utilizes the RakNet and networking libraries, as well as SUtil and MySql for the database. To allow this to work, the original client was updated to allow for connection to the new server software, as well as the decoding of captured network packets that were gained when the game was live. This document will give some high-level explanation on the files and resources used, as well as references to be able to learn the concepts needed to get involved with development.

For more information, please see the [readme.md](https://github.com/jaller200/LUNIServerProject/blob/master/README.md)

##Resources you’ll need (tutorials for how to use each of these given later in the document) [Links to be added]
###Files
Client-Nexus 2
Server source-Latest stable or development release, as appropriate
Decrypted captured packets
###Programs
[Visual Studio 2013](https://www.visualstudio.com/products/visual-studio-community-vs)
[XAMPP](https://www.apachefriends.org/index.html)-Note XAMPP is meant for development and is not secured, and Apache (being a web server) opens up your computer to incoming internet traffic. Use with caution, preferably on a virtual machine, hosted server (in which case a regular MySQL and Apache install might be preferable) or unconnected to your network. Version 0.5.1 is the last version that does not require MySQL for information saving (Apache is needed for the PHP-based MySQL admin console).
###References
[Known information about packets](https://docs.google.com/document/d/1v9GB1gNwO0C81Rhd4imbaLN7z-R0zpK5sYJMbxPP3Kc/edit)

##Learning Tools and Concepts (Tutorials)

###Step 1: Talking to computers (programming in C++)
Tutorials on C++ can be found fairly easily, it just takes a quick Google search. If you want a quick suggestion, I would take a look at [Learn C++](http://www.learncpp.com/) (if text is your thing) or [Bucky’s C++ Tutorials](https://www.youtube.com/watch?v=tvC1WCdV1XU&list=PLAE85DE8440AA6B83) (a video playlist which I’ve personally seen part of). However, do note that these do not use Visual Studio. If you want to be able to get more direct instruction with that, just search for that (hopefully that will be looked into later). The .net libraries are most likely not being used in LUNI, so it may actually be beneficial to just use one without the extra libraries, unless you’re particularly wanting to learn them. However, do know that when following along with the tutorials, you’ll need to set up your file in Visual Studio a little differently. When creating a new file, make sure to choose Win32 Console Application. Also, run using ctrl-f5 to require a key to be pressed before the console window is closed.

###Step 2: Storing information
MySql is a database, which is similar to a bunch of spreadsheets which are linked together and easily accessible to read and write to by a program. [Placeholder for tutorial, need to find one]

###Step 3: Getting computers to talk to each other (learning about networking)
So, what’s a packet, TCP, IP, ports, and all that stuff? How can computers even communicate anyhow? I’ve found a good [networking video series](http://www.microsoftvirtualacademy.com/training-courses/networking-fundamentals) by Microsoft.

###Step 4: Dealing With Packets
[Placeholder for tutorial]

###Step 5: MMO networking with RakNet
The first way you can learn is through the manual. You’ll probably want to start with the first 3 or 4 sections of the Quick Start, then move on to The Basics. Also take a look down the page in case there is something else that might be of importance or helpful to you. The RakNet source code is pretty well commented, so any other questions will almost certainly be answered in the header file for the related code. Hopefully a tutorial can be made specifically for LUNI at some point in the future.

###Step 6: Syntax for information in packet information docs
Wikipedia has a [good explanation](http://en.wikipedia.org/wiki/Extended_Backus%E2%80%93Naur_Form) of the metasyntax (how a metalanguage, which is a language about a language, is described) used, and from there you can read their definition of how they define the packet info. That’s quite a lot of meta, but it helps in understanding what’s going on.

##Structure of LUNI Server
[Class diagram of program (server), data model of database, explanation of each part, and general flow of execution]

##Where to Start Developing
[Todo list with items (specifically software ‘segments’ NOT features) to be implemented and what (fairly) specific tasks need to be accomplished in each]

##[How to share developments, find help, discuss, etc.]