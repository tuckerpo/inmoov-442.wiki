**CSE442: Software Engineering InMoov Team Contract Revision 3**

**Nse Obot, William Sherwood, Simon Wei**

**11/7/17**

**Mission:**

To gain hands on experience in the development and advancement of humanoid robotics 

**Background:**

Currently, gaining access to a dexterous, bipedal, life size humanoid robot is prohibitively expensive. The few platforms available on the market often exceed an Ivy League tuition by an order of magnitude, or more concretely a single unit is about $500, 000 or half a million dollars. Even models designed to reduce cost still tend to be in the tens of thousands of dollars per unit. 
Furthermore, even if someone were to acquire one of these units, the technical expertise necessary to effectively operate these systems often requires a team of skilled technicians and researchers that have earned PhDs in a field relevant to robotics.  

One of the main contributing factors to this barrier to entry is the sheer complexity of designing and building a humanoid robot and the advanced concepts necessary to realize bipedal motion and whole body motion control.  
Since we are not a team of highly skilled technicians, nor have we surpassed a Ph.D level curriculum relevant to robotics, we decided to explore existing robotics simulators and existing robotics projects that we could utilize given our comparatively limited intellectual and financial background. Specifically, we chose the choreonoid robotics simulator due to the fact that it is open source, contains many examples of bipedal robots and is the main simulator that is used by a globally renowned humanoid robotics research center in Japan’s National Institute of Industrial Science and Technology (AIST). 

Furthermore, we know that we can quickly and easily create a simple “hello world” plugin with this simulator using the “hello world” example that is provided. So, developing a kinematics plugin can occur in various stages. First we need to learn how to move joints, then from that we can build an MVP that utilizes that knowledge to perform particular motions, and finally we can expand or add to our MVP primarily by exploring how to apply physics to the robot and how to manipulate the robot with a physics engine running. 

In addition, we hope to contribute to the InMoov Open Source 3D Printed Humanoid project by focusing our efforts on potential leg designs. Unfortunately, modeling, mechanical design, and electronics configuration/design do not seem to have much weight in CSE 442. Therefore, despite being the ideal concreate vision of this project, CSE 442’s nearly exclusive focus on students writing software will likely mean that the model we use for development will simply be one of the models provided in choreonoid. However, if time allows, it would be fantastic to be able to use the plethora of stl files at inmoov.fr, thingiverse, and the like, to have our model match the aesthetics of the InMoov robot both in legs and the already completed upper body design. Furthermore, if we could approximate the inertial properties of each piece of the InMoov robot, we could then use that information to create a realistic simulation of the InMoov robot’s behavior. From there, we could better assess potential leg designs, and likewise determine the inertial properties of the legs, combine them with the upper body, and have a full InMoov robot in simulation. Since even just developing and incorporating these models is considered outside of the scope of the course, this project will hopefully be continued into CSE 453 where the hardware aspects could be modeled. 


**MVP**

A Choreonoid kinematics plug-in aimed at prototyping bipedal mobility of the InMoov open-source life size 3D printed humanoid robot.
Note* Due to the constraints of CSE 442 our MVP will likely not contain anything that likens to the InMoov robot. However, this will hopefully be implemented in CSE 453, or if time allows near the end of CSE 442. Likewise, the emphasis on bipedal mobility is based on the current state of the InMoov project i.e. it would be wonderful to create useful legs for the InMoov robot. However, as described above the sheer complexity involved in a full realization of such a mechanism may be best left to a team of Ph.D. students with access to the resources necessary to fabricate such a mechanism. Likewise, even the software for modeling the bipedal motion would involve an intricate feedback system that would probably require an advanced understanding of physics, mathematical modelling, and control theory in addition to the technical skills necessary to implement that understanding in software. 

Also, Kinematics not to be confused with dynamics, deals with the motion of objects without regard to masses or forces. Thus, it is sometimes considered the “geometry of motion.” Whereas dynamics considers how the actions of forces affect the motion of masses. In simpler terms, a basic kinematics tool essentially takes in equations/code regarding motion and produces some sort of animation, but incorporating dynamics enables this tool to provide valuable insight into how a model might actually behave in the real world. Therefore, we are considering incorporating a few add-ons regarding physics and basic control of the model in a simulated environment. 

Considering the note above, a more concrete and simplified description of our MVP would simply be a choreonoid plugin that allows the joints of a robot model to be moved based on predefined equations of motion or “geometries.” Essentially, our MVP will move the joints of the robot along the geometries of particular animations that we define in the code.  


**Add-on features**

1. Enable physics to be applied to a model.

This will require finding and using some sort of physics engine in choreonoid and getting it to work with one of the models. To clarify the scope of this add-on, we are simply finding and understanding how to apply a physics engine, not writing one from scratch. Once the physics engine is applied we will be beyond kinematics and exploring the dynamics of humanoid robots. 

Specifically, for choreonoid, this will involve a controller i.e. a piece of software or hardware that regulates the behavior of a system. A controller, being the basic unit of control theory, is conceptually rather palatable i.e. given a set point and the current position find the control signal that will efficiently move the system from the current position to the set point. However, even a very simple controller for a humanoid robot will likely contain PID control loops. Without an adequate background in calculus and control theory PID controllers can be very challenging to work with. So, once we have a controller we will work on actively understanding the dynamics involved by integrating the controller with some method of giving the robot commands. More concretely, we could implement add-on 2. 
Note* Choreonoid is designed such that a controller developed to work with a model in the simulator can be applied directly to an actual robot. The reality of robotics development is rarely that smooth, but it is interesting in the sense that whatever is modeled in choreonoid could potentially be built and used almost the same way as it was simulated. So, if we were to integrate the InMoov project into a model, we could also explore the development of various controllers for the InMoov robot. 

2. Allow keyboard input to move the leg joints of model while physics is applied. 

When a user clicks on a particular key or keys, the robot’s behavior will be augmented from the original definition of the controller to allow its leg joints to move. Particularly, we are interested in developing a better understanding of how the controller affects the behavior of the robot, by modifying aspects of the controller when a key is pressed. In simpler terms, this add-on allows the user to send a command to the robot to move its legs. 

3. Allow the physical properties of a model to be modified from the simulator. 

Despite the limitations of CSE 442 we hope to progress towards potential work in CSE 453 by writing software that can modify models. Choreonoid is primarly in C++, but it also has a python console. So, we may be able to write a python script that enables this functionality, or even find a way do so directly in C++. 
However, due to choreonoid’s monolithic software architecture, it may not be reasonable or even possible to implement this in C++, because accessing/modifying a model’s properties may affect other aspects of the simulator. During runtime, this could be disastrous causing the whole monolith to crash. Conversely, developing the first two add-ons will likely be facilitated by this architecture. Since there is only one instance of essentially everything in memory, it is likely that physics engine will be simply be applied unilaterally to everything in the simulation, and likewise the keyboard input can be utilized unilaterally with any aspect of the simulator that requires it. 

Note* In theory this monolithic software architecture makes initial development faster and adding new features simpler as well as relatively uniform. However, this is not the case for people who are inexperienced with the particular details of the monolith. In fact, for new developers, a monolithic architecture can be extremely daunting. In addition, due to the fact that choreonid has been in development for over 4yrs and now has 22 contributors, nearly 2,500 commits, the latest commit being about a week ago with a total of nearly 75,000 lines of code added in the last month, choreonoid’s monolithic architecture and endlessly growing code base may dismay even seasoned software engineers. Despite this, we are confident that we can complete at least one of our add-ons. 

**User Story**

By presenting our foray into developing software for humanoid robots, we hope to lower the barrier of entry for humanoid robotics developers. In addition, if time allows, we would like to contribute to the InMoov project by integrating the stl files for the InMoov robot into a model and having it available for other developers or even non-technical users to interact with and build upon. 

**Team Roles**

Nse Obot - Kinematics logic, team lead

Simon Wei - Graphics/Kinematics

William Sherwood – Graphics