CSEE 5590-0002/COMP-SCI 490-0002: Web/Mobile Programming
Web Lab - Source Code – Lab1

Team ID – 3
Team Members – Roshna Toke (23)
			Manaswini Vedula (24)
			Yamini Saraswathi Bommineni(3)
                                                       Task-1: MOOC
Massive open online course (MOOC) web application
Introduction
Creating a Multi-page responsive website using HTML, CSS, and JS. MOOC is a Massive open online course web application. This Website offers courses from Software and Hardware fields. Students can register and enroll in the courses or can just explore the courses by logging in as a Guest User.
Features
1.	The Website allows Users to register through the SignUp page and once the users register, they will be redirected to the Login page. They can log in with their credentials to explore and enroll in the courses.
2.	One can also just explore the Website without registering by logging in as a Guest User.

3.	It has My Profile section where it displays User’s Personal and Contact information.

4.	My Courses section displays User’s recently enrolled courses and all his courses.

5.	The explore section has two fields, namely Software Development and Hardware. Each of these fields contains courses on two different levels ( Advanced and Basic).

6.	This Website is a responsive Web page application.
Approaches
	
The meta viewport tag makes the pages responsive for all the window sizes. The below part of code is added in every html page to make all of them responsive.
![](https://github.com/Yamini-Saraswathi/Demo/blob/master/labb1/1.png) 
 
Login Page contains Login, Signup, and Guest User buttons. If the user wants to log in as a Guest User, he can just click the Guest User Button to explore the Website. If the user is already registered and enters the correct credentials, he/she will be directed to the Home page. In case the user enters the wrong credentials, a warning message appears. The logic is written in the JavaScript function within the script tags.
![](https://github.com/Yamini-Saraswathi/Demo/blob/master/labb1/2.png)
 
 
Signup Function registers new users. It shows a warning message if the user tries to login with the same name which has already been registered earlier.
![](https://github.com/Yamini-Saraswathi/Demo/blob/master/labb1/3.png)
 
The Home page displays the username on the top right corner with a logout option right beside it. On the other side My Profile, My Courses and Explore sections are displayed.
![](https://github.com/Yamini-Saraswathi/Demo/blob/master/14.png)
 
 
 
WorkFlow
![](https://github.com/Yamini-Saraswathi/Demo/blob/master/labb1/4.png)

 
Invalid credentials
![](https://github.com/Yamini-Saraswathi/Demo/blob/master/labb1/5.png)

 
For wrong credentials
![](https://github.com/Yamini-Saraswathi/Demo/blob/master/labb1/6.png)

Signing up for new users
 ![](https://github.com/Yamini-Saraswathi/Demo/blob/master/labb1/7.png)

Home page after logging in
 ![](https://github.com/Yamini-Saraswathi/Demo/blob/master/labb1/8.png)


My profile with Personal and Contact information
 ![](https://github.com/Yamini-Saraswathi/Demo/blob/master/labb1/9.png)
 
My Courses
 ![](https://github.com/Yamini-Saraswathi/Demo/blob/master/labb1/10.png)

On clicking enrollments till date, the website displays all the user courses
![](https://github.com/Yamini-Saraswathi/Demo/blob/master/labb1/11.png)

Explore displays two fields
  ![](https://github.com/Yamini-Saraswathi/Demo/blob/master/labb1/12.png)

Advanced level in Software Development field
![](https://github.com/Yamini-Saraswathi/Demo/blob/master/labb1/13.png)

Basic level in Hardware field
  ![](https://github.com/Yamini-Saraswathi/Demo/blob/master/labb1/14.png)
Making Website responsive 
 ![](https://github.com/Yamini-Saraswathi/Demo/blob/master/labb1/15.png)
Parameters
Providing few User Credentials
Username      Password
Yamini            Yamini@123
Manaswini     Manaswini@123
Roshna           Roshna@123
Nagababu      Nagababu@123
Guest Users can directly view the courses.
Conclusion
We have learned how to use CSS, Javascript with Html to make responsive

Task-2: Snake Game

A] Introduction:
Developing a basic Snake game using Angular, Typescript and Html. In this game, the user can select one of the three types. The score we are saving to check the overall best score.
B] Objective: 
The main objective of this game is to get knowledge of Angular and Typescript by making this basic Snake game. The following are some instructions to play the game.
1.	The player can use arrow keys for playing snake games in a given square container. (Up/down/left/right)
2.	There are three levels. (1. Classic, 2. No Walls, 3. Obstacles)
3.	In the classic game, the player should not touch the walls of the container, if he/she touches then the game will be over.
4.	In the No Walls game, there are no restrictions on the wall. A player can move anywhere on the board but, the only a snake should not touch itself otherwise the game will be over.
5.	In Obstacles mode, there are the number of square obstacles on a container, if snake touches that or itself or to the walls then the game will be over.

C] Approaches/ Methods:
1. In component.html file, we have created containers and board views of the game.
Also, the schema of view with the div elements.
![](https://github.com/manaswinivedula/web_mobile/blob/master/webLabfinal/WebScreenshots/capr1.png)
 
2.  Based on the player's key event its next direction will get decided and the next direction shouldn’t be in the opposite direction of the current way of a snake.
 ![](https://github.com/manaswinivedula/web_mobile/blob/master/webLabfinal/WebScreenshots/capr2.png.png)
3. 
  ![](https://github.com/manaswinivedula/web_mobile/blob/master/webLabfinal/WebScreenshots/capr3.png)
4. We added obstacles based on random number generation.
  

![](https://github.com/manaswinivedula/web_mobile/blob/master/webLabfinal/WebScreenshots/capr4.png)

5. When the player touches the walls or touches itself or collides with obstacles then the following code will work.
  
![](https://github.com/manaswinivedula/web_mobile/blob/master/webLabfinal/WebScreenshots/capr6.png)

6. When the user is making the best score then the previous best score gets updated. And, this code is written in a service file so that other components also can use the same best score.

  
![](https://github.com/manaswinivedula/web_mobile/blob/master/webLabfinal/WebScreenshots/capr8.png)

D] Workflow:
1. User Interface of Game:
 
![](https://github.com/manaswinivedula/web_mobile/blob/master/webLabfinal/WebScreenshots/capr9.png) 








2. After Cling on start game, the player can see three modes:
 
![](https://github.com/manaswinivedula/web_mobile/blob/master/webLabfinal/WebScreenshots/capr10.png)
 
3. Classic Mode: When a player touches the walls then the game will be over.
  ![](https://github.com/manaswinivedula/web_mobile/blob/master/webLabfinal/WebScreenshots/capr11.png)
 
  ![](https://github.com/manaswinivedula/web_mobile/blob/master/webLabfinal/WebScreenshots/capr12.png)
 
4. No walls: No restriction of walls but if it touches itself then the game will be over.
 
 ![](https://github.com/manaswinivedula/web_mobile/blob/master/webLabfinal/WebScreenshots/capr13.png)

5.Obstacles mode: Snake should not touch walls and obstacles and itself, the game will be over.
 
 ![](https://github.com/manaswinivedula/web_mobile/blob/master/webLabfinal/WebScreenshots/capr14.png)

E] Dataset and Parameters:
We are using keycodes of arrow keys for snake movements (up/down/left/right).
The best Score is storing in the local storage of Angular.
F] Evaluation and Discussion:
Future Scope: We will improve the design of snake, obstacles and by giving different fruit images for each level. Making page responsive by adding a meta viewport tag.


G] Conclusion: 
While developing this game, we got advance knowledge of Angular and its implementation in typescript. Also, I learned Snake game different functionalities.

Task-3: Google Knowledge Search API
A] Introduction:
Developing a basic angular application for Google Knowledge Graph Search API using Angular Framework.
B] Objective:
The primary objective of this task is to search the basic terms like name, Place, animal or a thing of a search and display the result related to each search.
C] Approaches:
1. First, we are taking the input from the input search box and then binding that to the display recipe module.
 
 ![](https://github.com/manaswinivedula/web_mobile/blob/master/webLabfinal/WebScreenshots/Capture1.PNG)
2. The second is we gave the Google API link and the key and have saved that JSON objects in a variable named Data.
 
 ![](https://github.com/manaswinivedula/web_mobile/blob/master/webLabfinal/WebScreenshots/Capture2.PNG)
3The third step is we have only displayed one Top result related to the search.
 
 ![](https://github.com/manaswinivedula/web_mobile/blob/master/webLabfinal/WebScreenshots/Capture3.PNG)

D] Workflow:
1. The UI of the application at the start looks like below with the text holder having name, place or thing for the user’s preference.
 ![](https://github.com/manaswinivedula/web_mobile/blob/master/webLabfinal/WebScreenshots/Capture4.PNG)
2. The result for the search word “angular”
 
 ![](https://github.com/manaswinivedula/web_mobile/blob/master/webLabfinal/WebScreenshots/Cap5.PNG)
E] Conclusion: By doing this task we got familiarity with the angular modules and the routing components.





