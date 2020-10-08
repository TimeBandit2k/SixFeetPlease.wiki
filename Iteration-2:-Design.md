# Six Feet Please: Student Social Platform



### Team info
Members: Sevin Hawkins, Cong Huan Tran

Team Name: Six Feet Please!

### Vision Statement
Students are slowly being moved away from the traditional classroom, in favor of online learning. With this change, there arises a new problem of students not getting that social interaction. We aim to create a social platform for students and instructors alike, to interact with one another, in a way that suits them best under the supervisor of the administrator.

### Features (fundemental function of the social platform)
- Allow the user to create a profile, which allows for further customization, such as an avatar, a personal bio, and likes and interests to be displayed. 
- Allow users to texting / calling directly with other users on the platform after adding friends together. 
- A suggesting algorithm will be used to recommend users of other students / instructor's likes and interests to connect people together. User can ignore this functionality entirely. 
- The user can create their social group or join an existing one (a server). A request will be sent to the admin to consider before a server can be opened and visible to every other users. The requester will be granted as the administrator of the server, and they can manage the settings as well as the members of the server.
### Extended features
- Admin of the server can grant different roles to the user, and which each role grant different access to the server management. User with no roles count as the lowest role - priority in the server.
- Admin of a server can give annoucement, or hold an event virtually on the Social Group.



### UML Diagram
![](https://cdn.discordapp.com/attachments/750473289545285772/763620675352395776/Social_Platfomer_UML_Diagram.png)



### Key use-cases
<Matching Algorithm> Suggest Connection (with other User)
(potential changes below)

Action: Suggest connection with other users
Actors: User and algorithm subsystem
Description: Using the information the user has provided on their profile, the matching algorithm will look work users with similar interests as them, and show each user a personalized list of other users who would be a good fit for them.
Stimulus: Once the user has given as much information as they wish to provide, the algorithm searches for users relative to the information given.
Response: A list will show suggested users, based on the information previously gathered.


Action: Managing user profiles
Actors: User and main system
Description: Every user has their own individual profile which they can put their information. For example, maybe a bio, a custom status, or maybe a different name to go by. 
Stimulus: User edits information on their profile
Response: System saves changes and updates the profile with any changed information.


### Architecture
#### Overview
For the very best of this social – platform project, we will have three main Architecture Design: **Server Hosting**, **User Interface**, and the **Suggestion Algorithm**. After extensive research, we have decided that we will replicate Discord API, reusing code and package that have been used for the mentioning application in order to host and complete our social – platform.
##### Server Hosting
One of the most important components of the social – platform. We will be using **WAMP Server**: an available tool to host a local server for this social – platform and is capable of hosting an online server to the world! Implementing for Windows, it also includes MySQL – of which will be used to store user’s data, message history, basic information – and PHP – needed tools to maintain communication between the User End and Client End, for example: constantly updating the User Status (Online, Idle, Offline), notify a new message, or a new user join the Voice Channel.
##### User Interface
To come along with the Server Architecture, a well – made and easy-to-use UI is required to handle the front-end process. We will be using a combination HTML of CSS to build the structure of Web as well as the Web Design, underneath it will be the JavaScript code – where some interaction from the UI will be made to synchronize with the Server.
##### Client 
We have decided that we will re-use and implement **WebRTC** – Website Real Time Communication comprised of networking, audio, and video components that is crucial to handle the communication between users – into our project. We are talking about hosting an immediate communication line between multiple users at any time in a server, and there can be multiple Voice Channels within a server too, so this will be the best free-source library to start with.
##### User Suggestion Algorithm
Along with the Server Hosting design, we will be using C++ - a custom script that is capable of taking advantage of the user’s information from the server and match them together. With all the information store as Library (we are still implementing on how to store the user’s data in the MySQL database, maybe as a binary tree), we will pick a user’s information as first handed, then scan through the list and match people between big categories (Majors and Interest) and small categories (other component such as year of birth, pre-described characteristics) 
#### All frameworks and libraries required (will be constantly update as the project moves on):
Developing Tools: Visual Studio (IDE), Node.JS, ParcelJS, Github (sure why not?)

Frameworks: Discord UI, Google – WebRTC, WAMP Server, jQuery JavaScript library, 

Languages: JavaScript, CSS, HTML, PHP, MySQL, C++.


