**Original Design By:** 
Sean Malloy, Matt Opsitnick, & Danielle Fassetta

**Project Description:**

The following information pertains to our original design of an Auto-Spotter embedded system.  The purpose of this prototype is to allow the user to safely bench press independent of a traditional spotter.  As the user bench presses, this system will follow the movements of the user as he/she bench presses.  If the user begins to struggle and needs assistance lifting the bar, he/she must only touch one end (or both ends) of the bar to either button located on the automatic arms to either side of the bench.  The pressing of either of these buttons will force the actuator arms up, taking the majority of the weight off of the bar therefore unburdening the user.  For added safety, in the unlikely event that either of the buttons on the actuator arms fail, there is also an emergency stop button located underneath the bench.  If the user presses this emergency stop button, the both actuator arms will immediately move up to the starting position, relieving the user of the bar weight.  

Full Demo Video: https://youtu.be/SAPEmpEBA-U

![](https://i.imgur.com/nq5vzxH.png)

**Figure 1:** Auto Spotter Bench Press prototype.

![](https://i.imgur.com/V7Zq5tz.png)

**Figure 2:** Schematic diagram for IRLED and IR Receiver connections, created using Fritzing. 

![](https://i.imgur.com/B6c1Qan.png)

**Figure 3:** Schematic diagram for linear actuators and push buttons, created using Fritzing.

Note: Actuators and IRLED's/IR Receivers were used utilizing one Arduino.  

**Components List & Function:**
* Linear Actuators:  Two, 100mm 63:1, linear actuators are used as the main lifting apparatus for the design.  These actuators move linearly in relationship to the movement tracked by the IRLED's and IR sensors. The movement of the actuators follows the arm movements of the user at a particular speed. Since the movement of the actuators is limited to one speed (63:1), for this prototype, the movement of the bench press bar is also limited to this speed.  A 6V adapter powered through a regular wall power outlet, and connected to the barrel connector on the Arduino, was also required to power the actuators. 
* RobotGeek Sensor Shield (RG-SENSHIELDV2): This shield provides 3-pin connector break out pins for each analog and digital input on the Arduino, giving each pin a direct line to the 5V power source and ground.  This shield was specifically used to ensure power to the linear actuators was regulated properly. 
* IRLED's/IR Recievers: Four IRLED's were used to create IR beams that the bench press bar passes through. The beams are positioned directly across (approximately 3 inches away) from four IR receivers.  As the bar passes through the IRLED beams, as each beam breaks (therefore not received by the IR receivers), the linear actuator position is reset.  This process allows the movement of the user to be tracked and mimicked by the linear actuators.  To ensure the IRLED's and IR receivers are aligned properly, four LED's were placed in the controls box and set to illuminate when the the sensors are aligned properly.  
* Assist Button/Emergency Button: Two buttons were utilized in the design.  The assist button (mounted on the right linear actuator bar holder) can be used by the user as an immediate assist if they can no longer press the bar upward. The user rests the bar directly on this button and it will cause both linear actuators to lift upwards to the maximum extension position. The emergency button (located within arms reach mounted directly underneath the bench) can also be pressed by the user to fully extend both linear actuators to the maximum extension position, elevating all of the weight from the bar off the user.  This button acts as a fail safe in case the assist button fails for any reason.    

**Design Process:**

*Bar Sensing:*
Determining how to sense the bench press bar's position began with researching proximity sensors. The original idea in the proposal was to use an ultrasonic sensor, but after more research it was determined that an IR range sensor would be better. An IR range sensor was borrowed and tested with simple code, but it was discovered that its ability to track the bar was limited. The bar had to be positioned directly over the sensor for it to work correctly, any movement to the sides would mess with the value output. For this reason it was decided to switch to IR beams to track the bar level, which works with any position of the bar. The code for driving the IR LEDs at the 38 kHz necessary for the IR Receivers was already known from a previous project. It was necessary to determine the optimal range and spacing of the sensors to create distinguishable beams. For this, trial and error determine that 1" spacing and a range of 4" worked best. This required setting the IR LEDs and Receivers inside tunnels to focus the beam. Indicator LEDs were included to verify that the IR beams were connected, and left in for the final version of the project as the beams were very touchy and needed adjustment occasionally. The code to get the IR sensors to set the level of the actuators was, again, trial and error, since it depended on the height the sensors and actuators were mounted at in relation to each other. When the bar is moving up the actuators could be set higher at a level than when moving down, so it was necessary to keep track of the previous state to determine the bars direction. The major challenge of the IR beams was ensuring that only the initial break was recorded and tiny breaks (ex: jitter) was ignored. For this, states were incremented and the Arduino's 'millis()' function was used to essentially "debounce" the signal and only record the initial break of the bar.

**References:**

General step up for the linear actuators referenced from the following link: http://learn.robotgeek.com/demo-code/119-arduino-linear-actuator-tutorial-button-control-of-a-small-linear-actuator.html
