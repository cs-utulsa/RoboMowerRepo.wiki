***
# Sprint Review #5
## Vision: 

We are creating a prototype robotic mower that will be able to cut patterns and designs onto a rectangular lawn. The prototype should function similarly to the Echo TM-2000 mowers that the university already uses. Our original goal is to create a GUI that presents two options to the user:

1. Choose a predesigned template to cut into the grass (Checkered, Stripes, etc.)
2. Upload a (simple) image/design to be cut

After choosing the pattern, the mower will execute an algorithm to cut the grass. This should allow the user to have a simple interface while the mower sends back its progress and feedback as it completes the design.

### Hardware: 
* Computer
* Raspberry Pi 3
* 2 DC Motors 
* Chassis 
* 2 Wheels connected to 
* Front Wheel 
* Battery Pack for Motors 
* DC Motor Controller 
* Battery Pack for Raspberry Pi 
* Blue Light Pack 
* DC Motors to Stepping Motor 
* DC Motor controllers to stepping motor controller 
* Omni Wheels 

### Software:
* **Code Editor:** Visual Studio Code, PyCharm
* **Languages:** Python, C, C# 
* **Operating System:** Windows 11, Raspbian 

## Product Backlog
[(*) is the backlogs that were chosen for this sprint]
* As a customer, I want a simple GUI to upload the image. (High Priority)
> * **Given:** I have an image to send
> * **And:** I upload it to the GUI
> * **Then:** It sends the data to the back-end and processes it for the RoboMower
> * Time Estimate: 5 hours 
> * Assigned: Aidan Schiavone
* As a developer focusing on hardware, I want to have a plan for building the RoboMower (High Priority) 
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
* As a user, I want the RoboMower to move (High Priority) 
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
* As a user, I want to be able to upload and use both JPG & PNG picture formats for the RoboMower. (Medium Priority) 
> * **Given:** I uploaded either a JPG or PNG image to the GUI 
> * **Then:** It should be able to run without any errors given back.
> * Time Estimate: 2 hours
> Assigned: Aidan Schiavone & Jeff Luong
> As a developer, I need my program to turn my image to convert it into black-and-white so I can turn it into a double array of binary numbers (High Priority)
> * **Given:** An image that the user uploaded 
> * **Then:** It should be able to process it and turn it into a double array of binary numbers
> * Time Estimate: 3 hours
> * Assigned: Jeff Luong 
* As a user, I need to get the progress that shows what is printed on the lawn (High Priority)
> * **Given:** I was able to upload the image to the GUI
> * **And:** The hub was able to process the image and able to send it to the mower
> * **Then:** The GUI should be able to show a progress report on what is printed on the lawn
> * Time Estimate: 5 hours 
> * Assigned: Tyler Tran, Aidan Schiavone, Parker Williams
* As a user, I need to be able for my Mower to detect the fence before hitting it (Medium Priority)
> * **Given:** The width and the length of the yard
> * **And:** There is a fence surrounding the yard
> * **Then:** It should detect the fence before turning 
> * Time Estimate: 4 hours 
> * Assigned: Ashley Jacobs, Xingzhou Li
* As a user, I wanted an update that my image was process by the GUI (Medium Priority)  
> * **Given:** The image that the user was to be processed
> * **And:** The GUI that can process the image 
> * **Then:** Should update the user that the image was processed
> * Time Estimate: 5 hours 
> * Assigned: Aidan Schiavone
* As a developer, I need to come up with a solution to make my RoboMower print more efficiently (High Priority)
> * **Given:** The RoboMower
> * **And:** The processed image
> * **Then:** Should get the directions by calculating using Trigonometry 
> * Time Estimate: 8 hours 
> * Assigned: Jeff Luong, Tyler Tran
* As a Hardware Developer, I need to modify to work with the Triangulation Program from the back-end (High Priority) 
> * **Given:** The instructions on how the program will work 
> * **And:** The amount of research paper
> * **Then:** Should able to list a number of parts to modify my RoboMower 
> * Time Estimate: 4 hours 
> * Assigned: Ashley Jacobs, Xing Zhou Li
* As a developer, I need to figure out how to program the Triangulation approach to help satifsy my hardware component (High Priority) 
> * **Given:** The research papers and resources 
> * **And:** The libraries to help program the approach 
> * **Then:** Should able to program the approach
> * Time Estimate: 4 hours 
> * Assigned: Tyler Tran, Jeff Luong
* As a developer, I need to figure out how my dot program can move by itself rather than key input to show that it work properly (High Priority) 
> * **Given:** The already worked on triangulation program
> * **Then:** Should able to program an algorithm to make it move by itself
> * Time Estimate: 7 hours 
> * Assigned: Tyler Tran, Jeff Luong
* As a front-end developer, I need to program a website that welcomes the user to a friendly UI and working buttons (High Priority) 
> * **Given:** BootStrap program and examples
> * **And:** Build tool program
> * **Then:** Should able to program a friendly UI welcome page with functioning buttons
> * Time Estimate: 6 hours 
> * Assigned: Aidan Schiavone, Parker Williams
* As a Hardware Developer, I need to figure out how to program the motors and assemble the prototype (High Priority) 
> * **Given:** The instructions, research papers 
> * **And:** GitHub Public Repo
> * **Then:** Should able to program the motor to function and assembled prototype #2 with the new 3WD Omni Wheel with Motors, Chassis, and RaspberryPi
> * Time Estimate: 7 hours
> * Assigned: Ashley Jacobs, Xingzhou Li
 


## Sprint 6 Goals

For the start of sprint 6, given the idea that we had two weeks of WowMe Presentation and a week of spring break, our main idea is that we know as a team that there are still a lot of things that we have to do to meet the end of our sprint 6 goals. While programming for the back-end and the hardware side was able to get a lot of things done and the front end was close to finishing, we put less amount of work into sprint 6 rather than the past few sprints we did in the past. For sprint 6, the goals that we plan on achieving before the end were: 

* Move the Prototype left, right, up, down, and go in a circling motion while also moving snake like
* Debug the program for the backend program and update the TurtleToRaspberryPi.py commands
* Put more progress on the website
* Complete Sprint Review #5 and update the GitHub with new issues for Sprint 7
* Complete our test for each team and have each team member complete a total of 3 test
* Test all three team program to see if it works properly and that they work properly with each other

### Sprint #6 Backlog 

### Front-End 

In this sprint, given that our website looks user-friendly and was able to navigate, we didn't put as much work as the other group such as the Hardware and the Backend. The only thing we did in this section updated the website a bit more. 

#### Minimum Viable Product (MVP) 
The website is the exact same layout as in the Sprint Review #4. Only a few updates were made and tests were conducted on the website to make sure everything was working correctly.

![image](https://user-images.githubusercontent.com/87620828/219532188-02a00f22-3906-4758-a7d5-4ecae192c0f3.png)

#### Test (These were test that was conducted front-end) 
![image](https://user-images.githubusercontent.com/87620828/228713424-51c1ff45-f727-4830-aa4d-210000874871.png)

Tester: Aidan Schiavone

![image](https://user-images.githubusercontent.com/87620828/228713508-50f9cd54-e50e-4b48-a124-8f6e4a7a158f.png)

Tester: Aidan Schiavone


<img width="931" alt="image" src="https://user-images.githubusercontent.com/32151546/228988885-2f89b692-1356-4bc8-b555-68b0e470375c.png">

Tester: Parker Williams

<img width="933" alt="Sprint6_PW_Test4" src="https://user-images.githubusercontent.com/32151546/228989073-8c34a868-fcd6-4108-acd1-d4423fd8fb02.png">

Tester: Parker Williams

<img width="932" alt="Sprint6_PW_Test5" src="https://user-images.githubusercontent.com/32151546/228989099-34693bbc-3c81-4a0c-9bd5-20d8876daca0.png">

Tester: Parker Williams

### Back-End 
The main goal for the sprint was to work on a new approach for the drawing program to send commands to the prototype. Best solution: Turtle Program. For this sprint, we are able to create a Turtle program that converts a 2D binary array to a Turtle program by creating a snake-like pattern. After that, we created a program that converts the turtle program into the Raspberry Pi commands, where we merged our Draw.py program into a TurtleToGPIO.py program. Finally, we created another program that converts the Raspberry Pi commands that will convert to Arduino commands, functioning our prototype on what it needs to do, when to turn on and off the blades, and when to move left, right, up, or down. For the Draw.py program, we tested the program that uploads a 2D binary array art of a boat to test if the algorithm is working correctly.

#### Minimum Viable Product (MVP) 
![image](https://user-images.githubusercontent.com/87620828/228417900-b5afedb0-e11b-4059-a0df-4fe932ce335c.png)

Algorithm For Draw.py that uses Turtle Library 

![image](https://user-images.githubusercontent.com/87620828/228417792-9c502fcb-d97d-456a-b9f8-47de8c9756d1.png)

A 2D Binary Array of a boat drawn on Draw.py

#### Test (These were tests that was conducted for the back-end) 
![image](https://user-images.githubusercontent.com/87620828/228417574-88d9d873-5b92-4346-a046-9eca205f4140.png)

Tester: Tyler Tran

![image](https://user-images.githubusercontent.com/87620828/228417638-96375ffb-bcf6-45d8-9757-6067e26613a1.png)

Tester: Tyler Tran

![image](https://user-images.githubusercontent.com/87620828/228417681-c2c7a95f-8864-417f-9cde-d8f93ddc40d0.png)

Tester: Tyler Tran

![image](https://user-images.githubusercontent.com/87620828/228710280-4f6f4f9c-1cd1-4bb1-98cd-eb7cfbaaa0a7.png)

Tester: Jeff Luong

### Hardware 
This primary goal was to program the Prototype to move. Given that our main objective was to just get it to move, we had user input to control the prototype by using the keys WASD. Our main goal was to have the prototype move up, left, right, and down while also using all of the omni wheels to complete the correct movement. 

#### Minimum Viable Product (MVP)
![image](https://user-images.githubusercontent.com/87620828/228982807-6057aed1-89b2-4e90-842a-81b57be82f9c.png)

![image](https://user-images.githubusercontent.com/87620828/228563446-065b8c71-7290-419a-98fb-05682700645c.png)

#### Test (These were tests that were conducted for Hardware)
![image](https://user-images.githubusercontent.com/87620828/228418655-a86b5a7e-cbe0-4b36-b5ff-d2c8c2673b3c.png)

Tester: Ashley Jacobs

![image](https://user-images.githubusercontent.com/87620828/228418671-6fb948c4-31ac-4b75-ac8a-4e7e7f2825f2.png)

Tester: Ashley Jacobs

![image](https://user-images.githubusercontent.com/87620828/228418686-0b4a7e06-5e7a-4670-ad35-25fb02a7a7d5.png)

Tester: Ashley Jacobs

![image](https://user-images.githubusercontent.com/87620828/228982457-de701221-a28a-4123-ac08-be56229b64ec.png)

Tester: Xingzhou Li

![image](https://user-images.githubusercontent.com/87620828/228982491-a34b4534-8297-4c86-aee9-01f141cddd20.png)

Tester: Xingzhou Li

![image](https://user-images.githubusercontent.com/87620828/228982563-f348586d-f566-464a-b362-b376a0a16811.png)

Tester: Xingzhou Li 

### Integration
Finally, the last thing that we did for our Sprint 6 was to test the integration part of seeing that the program working together. We tested it to see if it works properly and understand the things that we need to fix for Sprint 7 to be ready for testing.

#### Test (These were tests that were conducted for Integration)

![image](https://user-images.githubusercontent.com/87620828/228710541-9e26f8d2-3398-4dd0-a45d-738a26b37772.png)

Tester: Jeff Luong

![image](https://user-images.githubusercontent.com/87620828/228710626-5d5d2e63-0582-4b1f-aede-c8e9ad77dabe.png)

Tester: Jeff Luong

![image](https://user-images.githubusercontent.com/87620828/228713349-01e0aed7-ab20-48dc-9b88-c5d3f41ee107.png)

Tester: Aidan Schiavone

### Burndown Chart 
![image](https://user-images.githubusercontent.com/87620828/228576410-a2ea4252-4d4a-46b3-9117-5c8178bebb4a.png)

## GitHub Update (3/29/2023)
* Updated both Hardware and Back End folders 
* Created a documented Sprint Review #5
* Issued and closed issues that needed to be completed before the end of Sprint 6
* Created a Milestone for Sprint 7
* Close issues after finishing the things we wanted to complete by the end of sprint 6
* Uploaded Draw.py, TurtleToGPIO.py, and GPIOToArudino.py to the Back End folder

## Team Assignments: 
### Team Members Sprint #6 Focus:
* Parker Williams: 
> * Continuation on the website with a nice UI and sign-in page 
> * Solder the Prototype and program the Hardware
* Tyler Tran: 
> * Programmed the Draw.py, TurtleToGPIO.py, and GPIOtoArduino.py program 
> * Worked on both the Sprint presentation and Sprint review
> * Maintained the GitHub Repository
* Ashley Jacobs 
> * Build prototype #2 with the new parts by assembling the parts
> * Wired the Raspberry Pi for the hardware 
> * Researched on more parts for the prototype
* Xingzhou Li
> * Program the motor code for the motor for hardware
> * Researched the motor and helped assembled the prototype
* Jeff Luong
> * Program the prototype to move
> * Hardwired the prototype
> * Researched Vive VR for Prototype
* Aidan Schiavone 
> * Continuation working on the website by providing an update 

### Roles: 
* **Product Owner:** Parker Williams
* **Scrum Master:** Tyler Tran
* **Designer:** Parker Williams, Ashley Jacobs
* **Back-End Developers:** Jeff Luong, Tyler Tran
* **Front-End Developers:** Aidan Schiavone, Parker Williams 
* **Hardware:** Ashley Jacobs, Xing Zhou Li 
* **Technical Writer:** Tyler Tran, Parker Williams

## Attendance For Sprint 6: 
* Scrum Meeting #1 (February 23): All Attended
* Scrum Meeting #2 (March 2): All Attended except for Xingzhou (Sick)
* Scrum Meeting #3 (March 28): All Attended except Aidan (Sick)




