# Software Requirements Specification 

****Real-time Chat Application****

Prepared by, 

* Bayezid Bin Zahid (1611942) 

*  Umme Sumaiya (1713042) 

*  Md. Adnan Uddin Chy (1713042)


North-South University,

Software Engineering (CSE - 327.10)

13th, March 2021

## Chapter 1

### Introduction 

“Real-time Chat Application” a web-based real-time chat application is for people to establish communication with each other. People of all ages and countries would be able to use it to chat with other people. Our main goal is to create a link between people with technology to communicate better. We are working to design such a system that will reduce a lot of hassles and will be user-friendly too. During this pandemic, it is hard for people to gather and enjoy a peaceful hangout. With the help of this application, people can share thoughts and make conversations from anywhere without coming into contact with any other soul.

### 1.1 Purpose:

The primary purpose of this "Real-time Chat Application" is to provide users a free, calm, stable platform to make conversation. Anyone can be able to use it. Take the example of a patient. They will be able to get treatment anytime without going to the hospitals. Doctors will be able to share their advice and precaution plans with patients using our application. The system offers excellent data protection on all user interaction levels and provides storage and backup facilities that are accurate and reliable. We will build this application using MySQL, PHP, and JavaScript. We will also connect it to the public host. So, people can find it and sign up to use it.

### 1.2 Intended Audience and User

This Software Requirements Specification are for 

• Developers 

• End users 

Developers: Developers who can review the project’s capabilities and more easily understand where their efforts should be targeted to improve or add more features to it (design and code the application – it sets the guidelines for future development). They can further update this project for betterment.

End-users: End-users of this application who wish to read about what this project can do. This the user guide for them to use this application properly.

### 1.3 Product Scope 

For the scope of the project “Real-time Chat Application", we will test as we build or make progress. We will start with the database. The database will be for the user register. Then we will add a menu, interface. We are near completion, we will do more testing. Upon completion, we will test to make it smoother and less buggy.

### 1.4 Risk Definition

As this is a web-based application so one of the main factors for this to work is the internet. The user has to make sure he/she has a proper internet connection. They must also safeguard their password from falling into the wrong hand.

## Chapter 2

****Overall Description****: The "Real-time Chat Application" main purpose is to make a secure connection between people. We are also trying to build up an easy/user-friendly interface for the people who have a little idea about websites and web materials. This project will make life comfortable. We believe this would help a lot to our users. Though we are new at this we are confident about our project.

## 2.1 User Stories 

## 2.1.1 As an outside/inside user 

User Story- Anyone who wants to visit the blood bank management web page or get information

As a User: I want to see the information and also might want to login into the admin panel. But if I only want to see the doctor's name or about the blood bank or their contact no. or how they can help people I can see that on this home page.

Confirmation/Acceptance criteria:

• This homepage is for all user, all can see this page and get an idea about this website

• User can see about the work or information about this website

• They can go to the login page through this page

2.1.2 As a donor User:

User story- if anyone wants to register as a donor and want to see the blood stoke list

As a donor User: First, I have to go to the login page to log in to the system then select the donor registration page for registering my information. Then after doing blood donation the registration will be successful and I will be able to see my information in the Donor list and my blood group will be safe in stoke blood.

Confirmation/Acceptance criteria:

• Donor can put their information in the registration field
• If registration is not successful then they have to do registration again
• Donor can see all the donor list and blood groups in the stoke blood list
2.1.3 As a blood receiver/collector:
User Story- I need blood so I want to get the information about the blood group or blood type.

As blood receiver: First I have to go to the login page to log in to the system then go to the stoke blood list for collecting information about the required blood type and group. After finding the required blood group from the stoke blood list, I have to complete my registration process as a collector and then I will able to collect my required blood if it is available in the stoke blood list.

Confirmation/Acceptance criteria:

• Collector can find their required blood group
• They also can see all the donors and the required blood group in the stoke blood list
• Collector can put their information in the registration field
• Collector also can check the out-stock blood list for checking if their required blood group is in stoke or not
2.1.4 As a blood exchanger:
User Story- I want to exchange the blood group with another blood bank if my required blood group or blood type isn’t available on the stoke blood list

As a blood exchanger: First I have to go to the login page to log in to the system then go to the exchange blood list for exchanging the blood group with another blood bank. After finding the required exchanger I have to complete the exchange blood registration process and then I will able to exchange the blood group with another bank. Then after I am done I can log out of the system and go back to the login page.

Confirmation/Acceptance criteria:

• Exchanger can exchange blood group with another blood bank
• They also can see the blood group of donors in the exchange blood list
• Exchanger can put their information in the exchange blood registration field

### 2.2 User Classes and Characteristics:

There will be five types of identity that can control the system: 

• Owner of the Project 

• Admin Panel 

• Developers 

• Communication Manager 

• User

****Owner of the project****: The owner has full access to all the stuff included with the project. The owner can able to make any updates in the project via developers if he wants. Also, he has the right to sell the project to others. In a word, He has the power to make any decision regarding the project.

****Admin Panel****: There can be one or multiple admins in the project. It depends on the owner. The admin has access to the central system and has the power to manage the project’s activity. If the admin wishes, then he can do make changes in the central database of the system. He can make the update of the project if the owner wants it. He has the power to monitor all the issues regarding the project and make changes if necessary.

****Developers****: Developers are basically working to develop the project like he has the power to change the theme of the project and make changes in the design in a particular part of the whole system. Include new features in it and so on. However, developers have limitations like they cannot get full access to the system like admin or owner. The only things he can develop the system as the owner and admin want.

****Communication Manager****: He is doing what is going on in the system. Like, He monitors the activity, the views of the project, how it works, and how the communication is going on with the users. In a word. He is just monitoring the things of the project and inform the monitoring update to the owner/ admin.

****User****: The user would be able to chat, see who is online. He has the power to delete his own chat if necessary.

### 2.3 Operating Environment:

"Real-time Chat Application" is a web-based online chatting system. To make user friendly we support it as it runs any platform. People using the Mac Book or People using Windows (all versions) can run this on their device readily. Linux user is also capable to run their device. There will be no problems running our project with any operating system.

### 2.4 Constraints: 

For every project, there are restrictions and risks. We need to consider them and resolved them to ensure the ultimate success of the project. Time scope and cost are the three primary constraints. • Time constraint: The time constraint means the complete timeline of the project, including the deadlines for each step of the project, and the date of the final deliverable roll-out. We need to take some steps for better time management. Such as planning, scheduling, and monitoring. • Scope constraint: The scope of the project determines its specific objectives, development process. Features and functions, in addition to the tasks required for the completion of the project. • Cost constraint: The cost of the project means the entire budget of the project. The budget of the project is not only resource cost. It also included both fixed and variable costs, including supplies, quality control, licenses, labor, and the financial influence of the project’s team members.

### 2.5 Assumptions: 

Since the application is web-based, we can assume that the user is familiar with the web browser. The user knows English just for conversation and properly browsing. Users will possess decent internet connectivity. The user has a smartphone, laptop, or desktop.

## Chapter 3

Requirements There are mainly two types of requirements. 

• Functional Requirement 

• Non Functional Requirements

### 3.1 Functional Requirements
 
This section will cover the functional requirements of the chat application. 

• Login Menu: This functional requirement is for prompting the user with the option to register for the chat application, logging in, or exit the program.

• Register function: This aspect of the login menu will ask the user for the name, username, and password of the client. The system will check if the username is available or not. It will close if the username is already taken and will go back to the main login menu.

• Photo Upload: The user can upload his/her photo during registration.

• Who is Online: This aspect will show who is online and will give the user the ability to click on a user and send a message to that user.

• Search Option: Users can search for other users using the search option.

• One on One Chat: Users will be able to communicate one on one. No one can see their chat.

• Different Browsers: The user can open the application with different browsers. Even opening in different browsers, users won’t get logged out.

• Login / Logout function: This aspect will ask for the username and password. Errors will occur if there is a blank, the username doesn’t exist, or the password doesn’t match with the username. If the username and password match, you are online and able to message anyone else online. This aspect will also give the option to log out of the chat application and will go back to the login menu.

• Public Host: We will make it in Public Host. Not Private Host.

### 3.2 Non-Functional Requirements:

These are the nonfunctional requirements of the chat application. This is basically the section that deals with the quality of the chat application rather than the functionalities of the application. 

• User Friendly: The chat application needs to be user-friendly when using its user interface. 

• Performance and stability: This will be a web application where all the users can access the website from anywhere in the world. And an admin team will monitor all users. So a huge amount of users can act at a time and can access the system all features at a time and it will not affect the system performance. 

• Safety: There will be a backup log so that damage or crush data can be recover. 

• Security: Users' all personal and external information safety is our main goal. Their Information will remain safe 

**Qualities**: The qualities of the systems are,

**Maintainability**: An integral part of this software is the maintenance one, which requires an accurate maintenance plan to be prepared during the software development. It should specify how users will request modifications or report problems. There will be certain key factors where our admin team will work on.

1.Our Team will monitor 24/7 if any user faces any uncertain problem. And if they find any, then they will certainly solve that. 

2.They will be working on future updates and will keep on updating and notifying users about it. 

3.They will also maximize efficiency, reliability, and safety.
 
4. The admin team will also make sure that the information and services that are authentic on the website are verified and correct.

**Usability**: The system will ensure as much user access as possible. And the system will also have access to accounts. 

**Testing during/after development**: Test the program and find any bugs or glitches in the chat application. Testing will take place as the application is developing, but the more developed it gets, the more testing will take place.