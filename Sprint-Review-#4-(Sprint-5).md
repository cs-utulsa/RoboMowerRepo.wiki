***
# Sprint Review #4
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
* As a user, I wanted an update that my image was process by the GUI (Medium Priority) * 
> * **Given:** The image that the user was to be processed
> * **And:** The GUI that can process the image 
> * **Then:** Should update the user that the image was processed
> * Time Estimate: 5 hours 
> * Assigned: Aidan Schiavone
* As a developer, I need to come up with a solution to make my RoboMower print more efficiently (High Priority)* 
> * **Given:** The RoboMower
> * **And:** The processed image
> * **Then:** Should get the directions by calculating using Trigonometry 
> * Time Estimate: 8 hours 
> * Assigned: Jeff Luong, Tyler Tran
* As a Hardware Developer, I need to modify to work with the Triangulation Program from the back-end (High Priority) * 
> * **Given:** The instructions on how the program will work 
> * **And:** The amount of research paper
> * **Then:** Should able to list a number of parts to modify my RoboMower 
> * Time Estimate: 4 hours 
> * Assigned: Ashley Jacobs, Xing Zhou Li
* As a developer, I need to figure out how to program the Triangulation approach to help satifsy my hardware component (High Priority) *
> * **Given:** The research papers and resources 
> * **And:** The libraries to help program the approach 
> * **Then:** Should able to program the approach
> * Time Estimate: 4 hours 


## Sprint 4 Goals

After getting ideas from the feedbacks from the open house, there is a lot things that needed to be changed to our Robo Mower. Things that we decided on changing was our Hub, a redesign update on our website to make it easier to look at for the users, and modifying our prototype with new parts. Given that our old approach was not efficient enough, we needed a new plan 

* Start implementing a new approach for our Back-End 
* Compile a list of parts to build prototype 3 for Sprint 5
* Update and add more features to the website 
* Complete Sprint Review #3 and update the GitHub with new issues 
* Research CNC Approach to see if it is efficient 
* Discuss our approach with the Department Chair of the Physics and Professor Burris in the Art Department 

### Sprint Backlog 

### Front-End 
The main goal for the team was to make the website to be a more friendly UI design to make it easier to look at for the user. Another goal was to these specific features to the website: Give an update to the user that the image was process and a display of the processed image 

#### Minimum Viable Product (MVP) 
![image](https://user-images.githubusercontent.com/87620828/214764942-cd065d36-5387-44a3-8b46-9e2cc3518687.png)

### Back-End 
The main goal for the team was to research the CNC approach. After discussing and finding the triangulation approach was more efficient, the main goal for the team was to program the Triangulation Approach for the RoboMower. This would calculate the angles of both triangles. 

#### Minimum Viable Product (MVP) 
![image](https://user-images.githubusercontent.com/87620828/214765055-1533aed7-d743-4824-91c9-3038d66f5bfc.png)

### Hardware 
This primary goal was to implement the parts to our prototype to make it adapt to our back-end program of using the Triangulation approach rather than the original approach that we did in the past. After getting the parts that we ordered for our prototype, we were able to implement/add the parts to the prototype. The main obstacle that we had was the instructions on how the motors were supposed to work, given that the instructions that were given to us were in Chinese. The good thing about our team is that Xingzhou Li speaks fluently in Chinese and was able to understand how to install and use the motors, defeating our one main obstacle. Below is our prototype with the parts installed. 

### Sketch for Prototype 2

### MVP Presentation
https://docs.google.com/presentation/d/1grdf8UcIw4qrv_1pyNE2MduMym8iE8IxAK40PCuysGs/edit?usp=sharing

### Burndown Chart 
![image](https://user-images.githubusercontent.com/87620828/214765293-ba0ff5f9-f529-40b3-9378-0f8a643f4b09.png)

## Github Update (1/25/2023)
* Merged updated GUI Folder and PyGame Folder (Triangulation Approach)
* Created a documented Sprint Review #3 
* Issued and closed issues that needed to be completed before the end of Sprint 4
* Created a Milestone for Sprint 4
* Close issues after finishing the things we wanted to complete by the end of sprint 4

## Team Assignments: 
### Team Members Sprint #4 Focus:
* Parker Williams: 
> * Discussed with Professor Burris about CNC Approach
> * Created the files on GitHub for GUI, Back End, and Hardware
> * Worked on the presentation for Architecture Presentation 
> * Worked on Sprint Review #1
* Tyler Tran: 
> * Collaborated with Jeff Luong on working on the Triangulation Approach
> * Issued and Closed issues on the GitHub
> * Merge pull request on the GitHub
> * Created the Sprint Review Wiki on GitHub and Sprint Review Presentation
* Ashley Jacobs 
> * Compiled a list of parts for next update to prototype for Sprint 5
> * Researched on CNC Approach and the parts that are needed for the project 
* Xingzhou Li
> * Research on the CNC Approach 
> * Assisted Ashley Jacobs with compiling the part list for Sprint 5
* Jeff Luong
> * Mainly worked on the Triangulation Approach for the Back-End Developmen
> * Worked on Sprint Review Presentation
* Aidan Schiavone 
> * Worked on the website for the Front-End Development 
> * Updated the website to make it more UI Friendly 
> * Added an update to give user an update that their image was a process 

### Roles: 
* **Product Owner:** Parker Williams
* **Scrum Master:** Tyler Tran
* **Designer:** Parker Williams, Ashley Jacobs
* **Back-End Developers:** Jeff Luong, Tyler Tran
* **Front-End Developers:** Aidan Schiavone, Parker Williams 
* **Hardware:** Ashley Jacobs, Xing Zhou Li 
* **Technical Writer:** Tyler Tran

## Attendance For Sprint 4: 
* Scrum Meeting #1 (January 26): All Attended 
* Scrum Meeting #2 (February 2): No Meeting
* Scrum Meeting #3 (February 9): Aidan Schiavone, Ashley Jacobs, Jeff Luong, Tyler Tran, Xing Zhou Li, (Parker Williams at Virginia for Cyber Corp)




