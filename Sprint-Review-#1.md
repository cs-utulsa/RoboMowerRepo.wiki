
***
# Sprint Review #1
## Vision: 

We are creating a prototype robotic mower that will be able to cut patterns and designs into a rectangular lawn. The prototype should function similarly to the Echo TM-2000 mowers that the university already uses. Our goal is to create a GUI that presents two options to the user:

1. Choose a predesigned template to cut into the grass (Checkered, Stripes, etc.)
2. Upload a (simple) image/design to be cut

After choosing the pattern, the mower will execute an algorithm to cut the grass. This should allow the user to have a simple interface while the mower sends back its progress and feedback as it completes the design.

### Hardware: 
* Computer
* Raspberry Pi 3
* ShangHJ 4 Sets DC Gearbox Motor TT Motor 200RPM Tire Wheel DC 3-6V 1:48 Male Connector with 1Pc L298N Motor Drive Controller Board for Arduino Micro: bit Smart Car
* Battery pack 
* Adafruit TB6612 DC/Stepper Motor Driver Breakout Board 
* Tape 
* A plank of wood
* 3D Printer
### Software:
* **Code Editor:** Visual Studio Code 
* **Languages:** C++, C# 
* **Operating Systems:** Windows 10, Raspbian  
* **Road Map Software:** Jira

## Product Backlog 
[(*) is the backlogs that were chosen for this sprint]
* As a customer, I want a simple GUI to upload the image. (High Priority) * 
> * **Given:** I have an image to send
> * **And:** I upload it to the GUI
> * **Then:** It sends the data to the back-end and processes it for the RoboMower
> * Time Estimate: 5 hours 
> * Assigned: Aidan Schiavone
* As a developer focusing on hardware, I want to have a plan for building the RoboMower (High Priority) *
> * **Given:** I have gotten the tools for the RoboMower and decided on going with a RaspberryPi 3
> * **Then:** I want to start creating a Blueprint for the prototype.
> * Time Estimate: 2 hours
> * Assigned: Xingzhou Li, Ashley Jacobs 
* As a user, I want to be able to have the RoboMower print the image on the grass (Medium Priority) 
> * **Given:** The Back-End processed the image and sent it to the Mower
> * **And:** The Mower is moving 
> * **Then:** The Mower should print the image on the grass
> * Time Estimate: 20 hours
> * Assigned: Ashley Jacobs
* As a user, I want to click a help button to give me information on how to use the GUI and the RoboMower (Small Priority)
> * **Given:** I need an understanding of how to use the GUI. 
> * **And:** Information about the RoboMower itself. 
> * **Then:** I can upload the image successfully.
> * Time Estimate: 5 hours
> * Assigned: Aidan Schiavone
* As a user, I want to be able to have my uploaded image processed for the RoboMower (High Priority) 
> * **Given:** I uploaded the image to the GUI 
> * **And:** The image was sent to the Back-End side of the RoboMower via Wifi
> * **Then:** I want the Back-End to calculate/process the image
> * Time Estimate: 20 hours 
> * Assigned: Jeff Luong, Tyler Tran
* As a user, I should be able to get a time estimation of how long it would take the RoboMower to print the image and display it on the GUI (Medium Priority) 
> * **Given:** The Back-End Processed the image I uploaded
> * **And:** The Mower is moving and printing the image onto the grass
> * **Then:** I should get an estimation of how long it would take the mower to finish mowing the image 
> * Time Estimate: 10 hours 
> * Assigned: Tyler Tran, Parker Williams 
* As a Developer, I need to create a UML Diagram of both the Back-End and Front-End of the RoboMower to get started (High Priority) * 
> * **Given:** The instructions on how the RoboMower works on TU 
> * **Then:** I should be able to identify the classes that I need to create for both the Back-End and the Front-End
> * Time Estimate: 2 hours 
> * Assigned: Tyler Tran, Parker Williams, Aidan Schiavone, Jeff Luong
* As a user, I need to RoboMower to detect obstacles so it does not accidentally run over something (Small Priority) 
> * **Given:** The RoboMower has the length and width of the fence
> * **And:**  The RoboMower is moving and printing the image
> * **Then:** It should detect obstacles that it needs to avoid when printing the image
> * Time Estimate: 15 hours 
> * Assigned: Tyler Tran, Jeff Luong
* As a user, I want the RoboMower to move (High Priority) 
> * **Given:** I uploaded the image through the GUI 
> * **And:** The Cut Algorithm was able to give the instructions 
> * **Then:** The RoboMower should be able to calculate the yard and move by the instructions the Back-End provided 
> * Time Estimate: 10 hours 
> * Assigned: Xingzhou Li
* As a user, I want a GUI that gives an example of how my image would look on the field. * 
> * **Given:** I uploaded the image to the GUI 
> * **Then:** It should be able to give an example for me to know how it would look on the field. 
> * Time Estimate: 4 hours
> * Assigned: Aidan Schiavone

[More backlog will be added to future Sprint Review]
## Sprint 1 Goals
* Create UML Diagram for RoboMower
* Create blueprints for RoboMower Prototype 
* Discuss which OS to use for the RoboMower and compile a list of parts to build the Prototype
* Implement the GUI 
* Create the classes for Hardware and Back-End 
* Complete Sprint Review #1 and update the GitHub
* Research on how the RoboMower work that is provided via Parker Williams

Our goal for Sprint Goal 1 is to get a clear start and a plan for our RoboMower. The main focus for this sprint was to have a design architecture on how our RoboMower would work between Front-End, Back-End, and Hardware. 

![Diagram](https://user-images.githubusercontent.com/87620828/195516638-be6e6093-979b-44fd-81cc-424e8c416f1d.jpg)

### Front-End 
The main goal for this team was to start implementing the GUI. To start, we first researched the best programming language to create the GUI to sync with the Back-End. Given that Aidan Schiavone was the most experienced with the programming language C#. The GUI just takes user input either in the form of file input or by them selecting a preset template already provided by the application. Once it has an image selected, it shows it in the preview box and when the user hits "run mower", it converts the image to grayscale so it can be sent to the hub controller. We were able to finish this right before the end of Sprint #1.

### Back-End 
The main goal for this team was to start composing the architecture of how are RoboMower project would work. Each team member that was assigned to Back-End Team was given a specific topic to research to help while also researching how the RoboMower at TU works via Parker Williams.

![image](https://user-images.githubusercontent.com/87620828/195517041-72ab7225-7a4e-4bb8-a53d-c0ea8c61ee64.png)

### Hardware 
The main goal we wanted to complete for sprint #1 on the hardware side was designing the blueprint for the RoboMower and the materials we would need. The first objective of completing was the decision to go with either a RaspberryPi or an Arduino. Tyler Tran met with an Electrical Engineer and advised to go with the RaspberryPi 3, given that it gives the option of Wifi and Bluetooth and the programming language would be in C++, the programming language that we decided on for the Back-End section of the RoboMower Project. After that, Ashley Jacobs and Tyler Tran met and worked on creating the plans and blueprints for the prototype of the RoboMower. Below are the final blueprints for the RoboMower. Lastly, Tyler Tran met with Professor Riley and was able for him to ask Dr. Hutchins for two boxes that composed of car parts for RaspberryPi for last summer's BootCamp. 

![blueprintMower](https://user-images.githubusercontent.com/87620828/195516806-546c668b-45b5-4fd2-8b34-1119ff8a3396.png)

### Burndown Chart 

![image](https://user-images.githubusercontent.com/87620828/195524786-7ddefa6a-f003-47dc-86f3-c2ed59259d7f.png)

[This is the first Burndown Chart. Will be better for Sprint 2]

## Github Update (10/12/2022)
* Created Sprint Review #1 on the Wiki 
* Created three Folders for GUI, Back-End, and Hardware where all members would able to push/pull
* Created the classes for each of the Folder in the Code section of the GitHub
## Team Assignments: 
### Team Members Sprint #1 Focus: 
* Parker Williams: 
> * Created UML Diagram and the layout of the RoboMowe 
> * Created the files on GitHub for GUI, Back End, and Hardwar
> * Worked on the presentation for Architecture Presentation 
> * Worked on Sprint Review #1
* Tyler Tran: 
> * Collaborated with Ashley Jacobs on working on the plans for building the prototype of the RoboMower
> * Gathered materials to use to build the Raspberry Pi
> * Worked on Sprint Review #1
> * Created the classes for the Back-End and Hardware for the RoboMower Project
* Ashley Jacobs 
> * Collaborated with Tyler Tran on working on the plans for the first RoboMower prototype
> * Provided the Raspberry Pi 3
> * Designed the Blueprints for the first RoboMower
> * Created the layout of the Architecture Design of the RoboMower 
* Xingzhou Li
> * Collaborated with Jeff and Parker on plans for the Back-End of the RoboMower. 
> * Provided resources on programming the hardware part for the RoboMower
* Jeff Luong (Computer Science)
> * Collaborated with Xingzhou and Parker on working on the Back-End of the RoboMower
> * Worked on Sprint Review #1
* Aidan Schiavone (Computer Simultion and Gaming)
> * Worked on the GUI with programming language C#

### Roles: 
* **Product Owner:** Parker Williams
* **Scrum Master:** Tyler Tran
* **Designer:** Parker Williams, Ashley Jacobs
* **Back-End Developers:** Jeff Luong, Tyler Tran 
* **Front-End Developers:** Aidan Schiavone 
* **Hardware:** Ashley Jacobs, Xingzhou Li 
* **Technical Writer:** Tyler Tran, Jeff Luong
## Attendance For Sprint 1:
* Scrum Meeting #1 (September 22): All Attended
* Scrum Meeting #2 (September 29): All Attended
> * Note: Parker Williams Attended via Discord because of Sickness
* Hardware Meeting #1 (October 4): Ashley Jacobs, Tyler Tran)
* Scrum Meeting #3 (October 6): All Attended
* Back-End/Front-Meeting (October 6): Jeff Luong, Parker Williams, Xingzhou Li, Aidan Schiavone
* Hardware Meeting #2 (October 10): Ashley Jacobs, Tyler Tran

## Presenation: 
https://docs.google.com/presentation/d/1Vr2exDUwsgukhi2T7h-EZFzt_DVJlm3wXlkYIggePFM/edit
