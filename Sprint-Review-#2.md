***
# Sprint Review #2
## Vision: 

We are creating a prototype robotic mower that will be able to cut patterns and designs onto a rectangular lawn. The prototype should function similarly to the Echo TM-2000 mowers that the university already uses. Our goal is to create a GUI that presents two options to the user:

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
* A Chassell
* 3D Printer
### Software:
* **Code Editor:** Visual Studio Code 
* **Languages:** Python, C, C#
* **Operating Systems:** Windows 10, Raspbian  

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
* As a Developer, I need to create a UML Diagram of both the Back-End and Front-End of the RoboMower to get started (High Priority)  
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
* As a user, I want the RoboMower to move (High Priority) *
> * **Given:** I uploaded the image through the GUI 
> * **And:** The Cut Algorithm was able to give the instructions 
> * **Then:** The RoboMower should be able to calculate the yard and move by the instructions the Back-End provided 
> * Time Estimate: 10 hours 
> * Assigned: Xingzhou Li
* As a user, I want a GUI that shows how my image would look on the field. 
> * **Given:** I uploaded the image to the GUI 
> * **Then:** It should be able to give an example for me to know how it would look on the field. 
> * Time Estimate: 4 hours
> * Assigned: Aidan Schiavone
* As a user, I want to be able to upload and use both JPG & PNG picture formats for the RoboMower. (Medium Priority) *
> * **Given:** I uploaded either a JPG or PNG image to the GUI 
> * **Then:** It should be able to run without any errors given back.
> * Time Estimate: 2 hours
> Assigned: Aidan Schiavone & Jeff Luong
> As a developer, I need my program to turn my image to convert it into black-and-white so I can turn it into a double array of binary numbers *
> * **Given:** An image that the user uploaded 
> * **Then:** It should be able to process it and turn it into a double array of binary numbers
> * Time Estimate: 3 hours
> * Assigned: Jeff Luong 
* As a user, I need to get the progress that shows what is printed on the lawn 
> * **Given:** I was able to upload the image to the GUI
> * **And:** The hub was able to process the image and able to send it to the mower
> * **Then:** The GUI should be able to show a progress report on what is printed on the lawn
> * Time Estimate: 5 hours 
> * Assigned: Tyler Tran, Aidan Schiavone, Parker Williams
* As a user, I need to be able for my Mower to detect the fence before hitting it
> * **Given:** The width and the length of the yard
> * **And:** There is a fence surrounding the yard
> * **Then:** It should detect the fence before turning 
> * Time Estimate: 4 hours 
> * Assigned: Ashley Jacobs, Xingzhou Li

[More backlog will be added to future Sprint Review]
## Sprint 2 Goals
* Send an image file from GUI to the backend
* Receive an image file from GUI to the backend
* Process an image file into an array
* Construct an algorithm to read an array to determine where to cut the lawn
* Complete the construction and implementation of the physical 

Our goal for Sprint Goal 2 is to create a one-directional communication line from the GUI to our RoboMower. The main focus for this sprint was to have the Hub be able to accept an image file from the GUI and process it for an algorithm to instruct how our RoboMower will cut the lawn.

### Sprint Backlog
https://github.com/orgs/cs-utulsa/projects/6


### Front-End 
This team's main goal was to generate an image file and send it to the Hub for processing. Here, the user is able to select an existing sample image for the RoboMower to cut or upload an image of their liking to the Hub. Once the user inputs an image, the image is then converted to monochrome and sent to the Hub.

![image](https://user-images.githubusercontent.com/87620828/199833836-2ae865fb-abc8-4417-b8f2-fadb1b2c355d.png)

### Back-End 
The main goal for this team was to receive a file from the GUI and process the image into an array. The idea that is sent to the HUB is in a .jpg format and is then converted to a .png and then to an array. Once an array of 0's and 1's resembling the color values in the image file is created, it is then written down onto a .txt file. Once the .txt file is created, the algorithm will read the array and determine how to instruct the RoboMower to cut the lawn.

![image](https://user-images.githubusercontent.com/87620828/199833769-055d1cc2-9194-4cbe-be33-465cb51f7477.png)


### Hardware 
the goal of the hardware team was to finish the construction of the RoboMower and implement simple driving instructions for the RoboMower to follow with a simple UI just to test our movement for our robot.

![image](https://user-images.githubusercontent.com/87620828/199833662-1042c024-b635-4ae9-85f0-1c3c4bd5d746.png)

### Minimum Viable Product (MVP) 
![image](https://user-images.githubusercontent.com/87620828/199834070-fcc1be9c-7201-46f0-a156-c4a6dbbf066d.png)

For our minimum viable product, our objective was to present a robot car, also known as prototype #1, that was able to complete the following movements: Foward, Backward, Left, Right, and Brake. For the Front-End Side, our objective is to create an actual working GUI that can accept images and have basic button functions, and turn images into black-and-white. Finally, for the Back-End side, we want our program to be able to turn a png into a 2D array of binary and have a class that goes through the 2D array. This would turn the blades on or off depending on the binary number. Above is our first prototype that was built and programmed by Hardware Team (Ashley Jacobs and Xingzhou Li)

### MVP Presentation
https://docs.google.com/presentation/d/1uH7mv3nGGGzKf8q3JcPsDhhher6_zrwWeUkICUUunnU/edit

### Burndown Chart 
![image](https://user-images.githubusercontent.com/87620828/199834166-58f7743e-91e7-4e56-823e-8f01908f1bd9.png)

Also, look at Sprint Backlog for more description. The three issues that were not completed was move to Sprint 3 given that Midterm played a part in not being able to complete all the issues by the end of Sprint 2.

## Github Update (11/1/2022)
* Added GUI Folder, Hub Folder, and Hardware Folder into the code section in the GitHub
* Created a documented Sprint Review #2 
* Issued and closed issues that needed to be completed before the end of Sprint 2
* Created a Milestone for Sprint 3 
* Close issues after finishing the things we wanted to complete by the end of sprint 2

## Team Assignments: 
### Team Members Sprint #2 Focus: 
* Parker Williams: 
> * Created the files on GitHub for GUI, Back End, and Hardware
> * Collaborated with Tyler on creating the cutting algorithm
> * Collaborated with Jeff on how the RoboMower will define a workable area
* Tyler Tran: 
> * Collaborated with Parker and Jeff on the Back-End
> * Created a cutting algorithm to process an array to instruct the RoboMower
* Ashley Jacobs 
> * Finished collecting parts for the RoboMower
> * Finished crafting the RoboMower and got it operational
* Xingzhou Li
> * Collaborated with Ashley to get the RoboMower operational
> * Focused on driving instructions to allow the mower to be operational
* Jeff Luong
> * Collaborated with Parker and Tyler on the Back-End
> * Created programs to receive an image and generate a binary array for the cutting algorithm
* Aidan Schiavone (Computer Simultion and Gaming)
> * Worked on the GUI to produce a JPG monochrome image file
> * Worked on sending the produced image to the Hub

### Roles: 
* **Product Owner:** Parker Williams
* **Scrum Master:** Tyler Tran
* **Designer:** Parker Williams, Ashley Jacobs
* **Back-End Developers:** Jeff Luong, Tyler Tran
* **Front-End Developers:** Aidan Schiavone 
* **Hardware:** Ashley Jacobs, Xingzhou Li 
* **Technical Writer:** Tyler Tran, Jeff Luong

## Attendance For Sprint 2:
* Scrum Meeting #1 (October 20): All Attended
* Back-End/Front-Meeting (October 21): Jeff Luong, Parker Williams, Aidan Schiavone
* Scrum Meeting #2 (October 27): All Attended
* Scrum Meeting #3 (November 1): Jeff Luong, Ashley Jacobs, Tyler Tran, Xingzhou Li, Aidan Schiavone