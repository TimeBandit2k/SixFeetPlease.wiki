# Six Feet Please: Student Social Platform



### Team info
Members: Sevin Hawkins, Cong Huan Tran

Team Name: Six Feet Please!

### Vision Statement
Students are slowly being moved away from the traditional classroom, in favor of online learning. With this change, there arises a new problem of students not getting that social interaction. We aim to create a social platform for students and instructors alike, to interact with one another, in a way that suits them best under the supervising of the ASU Commettee.

### Features
- Allow the user to create a profile, which allows for further customization, such as an avatar, a personal bio, and likes and interests to be displayed. 
- Allow users to texting / calling with other users on the platform by adding friends together. A suggesting algorithm will be used to recommend users of other students / instructor's likes and interests to connect people together. User can ignore this functionality entirely. 
- The platfomer's suggesting algorithm will only use the information provided from the user (major field, interests and hobbies, date of birth, and roles at the University) to provide suggestion on connection between user in the platform.
- The user can create their social group or join an existing one, whether they are a teacher or student (with the approval of the ASU IT Deparment to create a social group). They can manage the settings as well as the members of the Social Group.
- Admin of a Social Group can give annoucement, or hold an event virtually on the Social Group.



### UML Diagram
![](https://cdn.discordapp.com/attachments/750473289545285772/757424803291594833/unknown.png)




### UI Design

![](https://cdn.discordapp.com/attachments/750473289545285772/757457820827254934/202009202248241000.jpg)


![](https://cdn.discordapp.com/attachments/750473289545285772/757457830390268014/202009202248241002.jpg)


![](https://cdn.discordapp.com/attachments/750473289545285772/757457834005889044/202009202248241003.jpg)


![](https://cdn.discordapp.com/attachments/750473289545285772/757457837663322162/202009202248241004.jpg)




### Key use-cases
#### <Matching Algorithm> Suggest Connection (with other User)


### Architecture
#### Server
Since it is a university based platformer, this project will intend to use ASU server in order to maintain the communication function.
#### Chat and chat formatting
Existing language frameworks like HTML and CSS will do good for basic text chat, as well as changing its format (Bold, Italic, Underline, Strikethrough, Spoil Tag).
#### Algorithm
We will put the user's ID into the database as tag name base on their similarities in: Year of Birth, Major, Interest, and Hobbies. 
#### Communication
We will mainly use PHP to communicate with the server (write new messages to the server, read message from the server, and implement a basic security protocal). Next, MySQL will help keep track of the active user and the social group. Finally, Jquery/Javascript will handle the client side functions (sending the message, check for new message, or filter message)
#### UI Design
We are considering to use either CSS or HTML language to handle the UI Design. 


