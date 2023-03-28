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
* As a developer, I need to figure out how my dot program can move by itself rather than key input to show that it work properly (High Priority) *
> * **Given:** The already worked on triangulation program
> * **Then:** Should able to program an algorithm to make it move by itself
> * Time Estimate: 7 hours 
> * Assigned: Tyler Tran, Jeff Luong
* As a front-end developer, I need to program a website that welcomes the user to a friendly UI and working buttons (High Priority) *
> * **Given:** BootStrap program and examples
> * **And:** Build tool program
> * **Then:** Should able to program a friendly UI welcome page with functioning buttons
> * Time Estimate: 6 hours 
> * Assigned: Aidan Schiavone, Parker Williams
* As a Hardware Developer, I need to figure out how to program the motors and assemble the prototype (High Priority) * 
> * **Given:** The instructions, research papers 
> * **And:** GitHub Public Repo
> * **Then:** Should able to program the motor to function and assembled prototype #2 with the new 3WD Omni Wheel with Motors, Chassis, and RaspberryPi
> * Time Estimate: 7 hours
> * Assigned: Ashley Jacobs, Xingzhou Li
 


## Sprint 5 Goals

For the start of sprint 5, after we got mostly our parts for the hardware, we understand that there is to both assembling the parts that we receive and the program that we need to program the new motors that came with our chassis. Things that we needed to update for this sprint were to modify both our front-end and back-end. Not only that, but we also had to conduct a test to see that all three teams' programs is working properly. For this sprint, we came up with the main plans. With the snow week happening in the first week of the sprint and exam week for the second week, we had trouble trying to make progress going until the middle of the second week of sprint #5. 

* Fully assembled the prototype with new parts
* Update back-end program where dot move by it self rather than having user input
* Update trig mathematics in the back-end program to make it more precise
* Complete Sprint Review #4 and update the GitHub with new issues 
* Create a website that has a friendly welcome screen and a sign-in page
* Test all three team program to see if it works properly and that they work properly with each other

### Sprint #5 Backlog 

### Front-End 

In this sprint, we wanted to create a landing page to create a presentable image for our project. Our current web application is functional, but not exactly the prettiest. A landing page allows us to create a more welcoming environment to future customers and investors. The following page was the result:

#### Minimum Viable Product (MVP) 
This page was made using the Boostrap toolkit. This allowed us to use templates and comonents to easily create a page to our needs. This page has a signicantly more inviting tone than the web application and can be used as an entry point for customers to login to their account and manage their devices. Clicking the "Go Mow" button leads to the following sign in page:

![image](https://user-images.githubusercontent.com/87620828/219532188-02a00f22-3906-4758-a7d5-4ecae192c0f3.png)


This is meant to show a proof of concept that the website could easily scale upwards with an increase in users. This login page would then redirect to our web application as shown previously.

![image](https://user-images.githubusercontent.com/87620828/219532228-2297269e-6bc7-4401-991e-346f4dd6d767.png)


#### Test (These were test that was conducted front-end) 
![image](https://user-images.githubusercontent.com/87620828/219531988-01e3834a-e933-43eb-91d8-c448f33255cc.png)
Writer: Parker Williams

![image](https://user-images.githubusercontent.com/87620828/219532011-e6d31911-9f43-49a5-9c76-ad8fbbaea252.png)
Writer: Parker Williams

![image](https://user-images.githubusercontent.com/87620828/219532058-bd1f8557-927b-44fb-bc13-6dc49a25526d.png)
Writer: Tyler Tran

### Back-End 
The main goal for the sprint was to modify the triangulation program so that it would be able to move the dot autonomously while giving the correct angles for both triangles by using an algorithm. At the same, we updated the mathematics of the trigonometry math to make sure that the angle are still correct. We completed several tests to make sure everything is working correctly with our program for the back-end.

#### Minimum Viable Product (MVP) 
![image](https://user-images.githubusercontent.com/87620828/219527811-947b53ed-e345-4b91-94ad-d659145aedb6.png)

#### Test (These were tested that was conducted for the back-end) 
![image](https://user-images.githubusercontent.com/87620828/219529066-bfe469a3-03e0-4505-8bea-9c652da71dec.png)
Writer: Jeff Luong

![image](https://user-images.githubusercontent.com/87620828/219529154-27bd25e8-327e-4106-8f30-02acabbb8168.png)
Writer: Jeff Luong

![image](https://user-images.githubusercontent.com/87620828/219529176-44f4c937-3ba5-4df8-8d4b-dc0406f2a646.png)
Writer: Tyler Tran

### Hardware 
This primary goal was to assemble the new parts that came in. At the same time, we researched programs on ways to control the motor and the prototype. Lastly, we did a few tests to understand what needs to be done for hardware for the next sprint. 

#### Minimum Viable Product (MVP)
![image](https://user-images.githubusercontent.com/87620828/219531153-fc42982e-42c2-4ccd-9d3d-a2d56ad325e0.png)

#### Test (These were tested that was conducted for Hardware)
![image](https://user-images.githubusercontent.com/87620828/219531236-a8e96504-10a4-4a0e-8bfe-5c9d59ed3765.png)
Writer: Ashley Jacobs

![image](https://user-images.githubusercontent.com/87620828/219531323-878d0f04-9bd4-47d1-a586-036a5e73666d.png)
Writer: Ashley Jacobs

![image](https://user-images.githubusercontent.com/87620828/219535522-c93c110e-b8b5-46a1-8017-39e35912f7f9.png)
Writer: Tyler Tran

### Integration
Finally, the last thing that we did for our Sprint 5 was to test the integration part of seeing that the program working together. We tested it to see if it works properly and understand the things that we need to fix for Sprint 6 to be ready for testing.

#### Test (These were test that was conducted for Integration)
![image](https://user-images.githubusercontent.com/87620828/219534794-9e69ef55-76c3-4c8b-8948-75b10165c89a.png)
![image](https://user-images.githubusercontent.com/87620828/219535427-e560557d-67b4-4a17-9220-011d5fc10878.png)

### Burndown Chart 
![image](https://user-images.githubusercontent.com/87620828/219527897-659f6bc9-e0a5-4ac9-b03f-2690056bfa23.png)

## GitHub Update (1/25/2023)
* Updated the Hardware Folder in main by merging the Motor Folder 
* Created a documented Sprint Review #4
* Issued and closed issues that needed to be completed before the end of Sprint 5
* Created a Milestone for Sprint 5
* Close issues after finishing the things we wanted to complete by the end of sprint 5
* Merged Updated Triangulation Folder onto the main (Has Autonomous Algorithm)
 
## Team Assignments: 
### Team Members Sprint #5 Focus:
* Parker Williams: 
> * Worked on the website with nice UI and sign-in page 
> * Worked on the presentation for Architecture Presentation 
> * Compiled number of tests for this sprint
* Tyler Tran: 
> * Programmed the algorithm for the Triangulation Approach program
> * Issued and Closed issues on the GitHub
> * Merge pull request on the GitHub
> * Created the Sprint Review Wiki on GitHub and Sprint Review Presentation
* Ashley Jacobs 
> * Build prototype #2 with the new parts by assembling the parts
> * Wired the Raspberry Pi for the hardware 
* Xingzhou Li
> * Program the motor code for the motor for hardware
> * Researched on the motor and helped assembled the prototype
* Jeff Luong
> * Helped with programming the motor
> * Continue with working on the back-end program
* Aidan Schiavone 
> * Continuation working on the website by providing update 

### Roles: 
* **Product Owner:** Parker Williams
* **Scrum Master:** Tyler Tran
* **Designer:** Parker Williams, Ashley Jacobs
* **Back-End Developers:** Jeff Luong, Tyler Tran
* **Front-End Developers:** Aidan Schiavone, Parker Williams 
* **Hardware:** Ashley Jacobs, Xing Zhou Li 
* **Technical Writer:** Tyler Tran, Parker Williams

## Attendance For Sprint 5: 
* Scrum Meeting #1 (January 26): All Attended 
* Scrum Meeting #2 (February 2): No Meeting (Snow Week)
* Scrum Meeting #3 (February 9): Aidan Schiavone, Ashley Jacobs, Jeff Luong, Tyler Tran, Xing Zhou Li, (Parker Williams at Virginia for Cyber Corp)
* Scrum Meeting #4 (February 14): All Attended 



