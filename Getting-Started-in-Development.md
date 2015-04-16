# Getting Started with LUNI Development

Note: This page is being highly worked on by Knightoffaith

LUNI Server is an effort to recreate the ability to play LEGO Universe by creating a server application that would function ideally the same (or very close to) the original when LU was live. The server is created using the C++ programming language in the Visual Studio 2013 development environment. This utilizes the RakNet and networking libraries, as well as SUtil and MySql for the database. To allow this to work, the original client was updated to allow for connection to the new server software, as well as the decoding of captured network packets that were gained when the game was live. This document will give some high-level explanation on the files and resources used, as well as references to be able to learn the concepts needed to get involved with development.

[More explanation about how development is currently structured, who is working on what, history of those who have worked on LUNI, etc. might be nice to include as well]

##Resources you’ll need (tutorials for how to use each of these given late in the document) [Links to be added]
###Files
Client
Server source
Decrypted captured packets
[CMS?]
###Programs
Visual Studio 2013
XAMPP [Need to specify packages? Not sure how the installation works]
###References
Known information about packets

##Learning Tools and Concepts (Tutorials)

###Step 1: Talking to computers (programming in C++)
Tutorials on C++ can be found fairly easily, it just takes a quick Google search. If you want a quick suggestion, I would take a look at Learn C++ (if text is your thing) or Bucky’s C++ Tutorials (a video playlist which I’ve personally seen part of). However, do note that these do not use Visual Studio. If you want to be able to get more direct instruction with that, I would suggest a search (I’ll look into that later). I don’t believe that the .net libraries are being used, so it may actually be beneficial to just use one without the extra libraries, unless you’re particularly wanting to learn them. However, do know that when following along with the tutorials, you’ll need to set up your file in Visual Studio a little differently. [Placeholder for explanation at a later date.]

###Step 2: Getting computers to talk to each other (learning about networking)
So, what’s a packet, TCP, IP, ports, and all that stuff? How can computers even communicate anyhow? I’ve found a good networking video series by Microsoft that it very informative: http://www.microsoftvirtualacademy.com/training-courses/networking-fundamentals

###Step 3: Storing information
MySql is a database, which is similar to a bunch of spreadsheets which are linked together and easily accessible to read and write to by a program. [Placeholder for tutorial, need to find one]

###Step 4: MMO networking with RakNet
The first way you can learn is through the manual. You’ll probably want to start with the first 3 or 4 sections of the Quick Start, then move on to The Basics, and read the section on Replica Manager. Also take a look down the page in case there is something else that might be of importance or helpful to you. The RakNet source code is pretty well commented, so take a look at that as well. See [find tutorial] which is a better resource [if we can find one, unless manual winds up being good enough].

###Step 5: Syntax for information in packet information docs
Wikipedia has a good explanation of the metasyntax (how a metalanguage, which is a language about a language, is described) used, and from there you can read their definition of how they define the packet info. That’s quite a lot of meta, but it helps in understanding what’s going on.

###Step 6: Creating new packets
[Seems like this is critical, hopefully someone can create a tutorial I can link to if there isn’t something already available that would work for this purpose. I honestly have no idea how synthetic packets and such would work myself, though this is a really critical piece of what needs to be done now.]

##Structure of LUNI Server
[Class diagram of program (server), data model of database, explanation of each part, and general flow of execution]

##Where to Start Developing
[Todo list with items (specifically software ‘segments’ NOT features) to be implemented and what (fairly) specific tasks need to be accomplished in each]

##[How to share developments, find help, discuss, etc.]