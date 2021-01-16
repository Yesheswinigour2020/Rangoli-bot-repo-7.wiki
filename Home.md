# **INTRODUCTION OF RANGOLI BOT**
In this system we tried to extend a very specific form of art i.e. Rangoli [1] and scale it up to apply on any surface using machine particularly computer.
Rangoli came into existence from two words Rang which means color and Holi which implies festival of colors. Rangoli is an articulation of the
imaginative self, regularly saw as a manifestation of representation toward oneself. Rangoli is the root of most profound sense of being thru
craftsmanship in India. Symmetry of the Rangoli brings unified consideration. In India especially in southern part Rangoli is a must seen art in front
of every house. It is believed that the moment you pass through Rangoli you are separated from the past and future and are compelled to stay in
present. You will have full focus in the event that you are going for into a house. Furthermore this is precisely what the rangoli does to one's brain
i.e. It has a relieving impact. Rangoli is an art of vibration example which was found by Indians a large number of years prior and been made a
piece of the way of life for otherworldly, tasteful & exploratory purposes. Rangoli is truly not a mechanical or fancy marvel. Technology is growing
at a pace. We have witnessed the invention of robots, machines, electricity etc. Industrial Robots can be used for different applications which simply
cut across industrial and personal purposes. They perform different tasks based on how they have been programmed or taught manually. More and
more HCI researchers are trying to make a mechanical device to draw what they visualize of. As the ideas and technologies develop, it’s clear that
drawing robots can be serious indeed. The development of service robot became popular recently due to the fact that society needs robots to relax
human from the tedious, exhaustive physical efforts and time consuming job. Recent generations of robots has even more resemble to humans like
drawing and artistic capacities as a hand drawn painting does not have the required looks as desired. This motivated researchers to design interactive
drawing robots that can mimic the complexity and style of human modeling of Rangoli by applying Computer Aided Rangoli mechanism. The project places emphasis on outdoor painting, a domestic application using small robots. 
# 2. RELATED WORKS
 Similar idea identified with this thought has been used to build up a framework which is remotely controlled by means of an Android device [2] by
a group of research individuals from New York Institute of Technology. The framework is implied for hunt mission under the rubbles in the event
of common debacles. The gadget used by them is sufficiently little to move over and go through tight spaces. As because of the light weight of the
gadget it can move over the rubbles without taking a chance with the lives of conceivable survivors. This framework uses sensors which devours a ton of vitality and in addition have higher expense.
In an alternate work a Wall painting robot [3] is used for picture painting in the outer walls, cleaning, tile division senses and repair work
without the inclusion of people to minimize the danger of life of individuals working in common structure development. However the fundamental
bad mark of this framework is that it needs an immense set up for legitimate working.
In another work a robotic system [4] was customized to paint letter sets using its Flex pendant. The Flex Pendant was utilized to
physically instruct the robot how to take after the ways for particular focuses of letters. The robot End Effecter was picked and mounted on the robot
to perform a powerful painting assignment. It was  modified in light of its usefulness.
        A smart device to design and fabricate graphics on uneven surface is described in [5]. Apart from painting graphics on uneven surface this
system omits the drawbacks of previously developed system related to this concept and also overcome throughout involvement of humans in due
course of painting
# 3 SETUP EXPLANATION:
The best part of this system is its interactive behavior with the haptic device shown in figure 2 which is carried out using optical sensor for
feedback. This feedback is processed and passed to Arduino [6] placed on the agent through wireless medium for controlling the movement of the
agent. Arduino is an open-source physical computing platform based on a simple microcontroller board, and a development environment for writing
software for the board. It is easy to implement, has a simple structure with huge functionality. In this system Arduino UNO board is used. Arduino
is connected to a wireless device ZigBee [7] for receiving signal from the system through ZigBee shield. For the movement of agent Johnson geared
wheels having 7inches by 6inches dimension is used, the agent is significantly denoted by a glowing LED on center of the sprinkler in order to
distinguish it from any other object in the vicinity of the camera. Johnson geared wheels are controlled by Arduino through Dual H-Bridge [8]
which accepts standard TTL logic levels and drive inductive loads such as motors. The Arduino is programmed to control the movement of the
agent and for spraying color shown in figure.5
Rangoli to be drawn is first browsed and then it is passed through an edge detection filter for extracting the edges of desired Rangoli. Layer 3
virtually project this edge detected image. The system begins examining starting with one corner then onto the next in a straight manner as it may
be. Here supposition is that the canvas will be of square or rectangular shape henceforth examining for the focuses is raster scanning method. All the 
3
while it likewise locates agent’s position at first glance which is projected in layer 4. While scanning, system compares layer1 and Layer3 of the
multilayered approach. In the wake of getting agent’s position system sends agent to first spot on Physical Layer or Layer 1. From there onwards the
system will begin spraying the color. The sprayed position and sprayed shape is checked by the camera where it is always sending the live status of
the depiction to the computer. Computer compares the sprayed image with the desired pattern which helps in keeping track of the working of the
system. A flowchart is depicted below in which explains the processing of this system.
![rangoli design](https://www.researchgate.net/profile/Suman_Deb3/publication/286451406/figure/fig2/AS:391394230325250@1470327064111/Haptic-device-agent.png)
# 4. SYSTEM DESIGN
The system is designed to perform traditional painting using open source framework with contemporary tools to create human drawing
environment like situation. The flowchart for accomplishing such task is explained below
![flowchart](https://www.researchgate.net/profile/Suman_Deb3/publication/286451406/figure/fig3/AS:391394230325251@1470327064153/Flowchart-of-the-system.png)
# 5. USER INTERFACE:
In order to have initial command from user to the system, an interface is designed. The figure 6 shows the interface designed for such system. In
screen1 of the interface live video from the optical sensor of the canvas is shown through which the movement of the agent can be tracked. This
screen is layer4 of multilayered approach. In screen2 the user uploads the image. Then using canny edge detection the edges of the image are
extracted which replaces the browsed image. This is projected in layer3 of multilayered approach. After further processing the command for moving
the agent and to sprinkle color is send to Arduino. Using the Arduino interface some predefined set of instructions is burn on to haptic device, based
on the instructions in the Arduino the agent move accordingly and sprinkles color. The interface also has some operational manual keys to operate
the haptic device in case of any problem occurred during its runtime.
![rangoli design](https://vigyanashram.files.wordpress.com/2017/01/15970584_607500396108280_1883389441_n1.png?w=208&h=155)

# 6. CONCLUSION AND FUTURE WORK
Focus of the work was to design a system which is capable of doing automated painting using haptic devices. Result shows that such system will be
effective even for painting graphics on uneven surface, which omits the drawbacks of prior systems. It is more effective as it also removes
throughout involvement of humans for working of the system. The graphics designed by this system will be more accurate as compared to humans
if the system is used with more calibers. As the communication between the agent and the system is through wireless medium hence it can be
accessed remotely. In this system the input taken was a colored image if the image is binary then there is no need of edge detection.
Instead of using computer it can be gotten to through PDA with the help of app, where in place of browsing an image they can draw it on
their Smartphone. This work can be stretched out to multicolored Rangoli. Few instruments can be appended to expand the usefulness of the system
like in the field of fossil science.
# 7. REFERENCES:
1. Rangoli website. [Online]. Available from URL: http://en.wikipedia.org/wiki/Rangoli, accessed on 12th Feb. 2015.
2. Yuxin Jing, et al. “ AndroRC: An Android Remote Control Car Unit for Search Missions” , in Systems, Applications and Technology
Conference (LISAT), 2014 , pp. 1 – 5
3. T. Gokyu, et al. “Development Of Wall Painting Robot” , in 13th ISARC, 1996, pp. 949-956
4. Ijeoma W. Muzan, et al. “Implementation of Industrial Robot for Painting Applications”, in International Symposium on Robotics and
Intelligent Sensors (IRIS), 2012 ,pp. 1329-1335
5. Jit Sengupta, et al. “Multilayered Optical Feedback for Controlling Haptic Devices”, International Journal of Computer Science and
Network, Volume 3, Issue 6 (online), 2014
6. Arduino, Arduino Leonardo [Online], Available: http://arduino.cc/en/Main/ArduinoBoardLeonardo, accessed on 10th Jan. 2015.
7. Zigbee,[Online], Available: http://en.wikipedia.org/wiki/ZigBee, accessed on 11th Jan.2015.
8. Dual H-bridge, [Online], Available: http://www.instructables.com/id/Arduino-Modules-L298N-Dual-H-Bridge-Motor-Controll/, accessed
on 10
th Jan. 2015.
