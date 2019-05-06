**Original Design By:** 
Sean Malloy, Matt Opsitnick, & Danielle Fassetta

**Project Description:**

The following information pertains to our original design of an Auto-Spotter embedded system.  The purpose of this prototype is to allow the user to safely bench press independent of a traditional spotter.  As the user bench presses, this system will follow the movements of the user as he/she bench presses.  If the user begins to struggle and needs assistance lifting the bar, he/she must only touch one end (or both ends) of the bar to either button located on the automatic arms to either side of the bench.  The pressing of either of these buttons will force the actuator arms up, taking the majority of the weight off of the bar therefore unburdening the user.  For added safety, in the unlikely event that either of the buttons on the actuator arms fail, there is also an emergency stop button located underneath the bench.  If the user presses this emergency stop button, the both actuator arms will immediately move up to the starting position, relieving the user of the bar weight.  

Full Demo Video:

**Components List & Function:**
* Linear Actuators:  Two, 100mm 63:1, linear actuators are used as the main lifting apparatus for the design.  These actuators move linearly in relationship to the movement tracked by the IRLED's and IR sensors. The movement of the actuators follows the arm movements of the user at a particular speed. Since the movement of the actuators is limited to one speed (63:1), for this prototype, the movement of the bench press bar is also limited to this speed.  A 6V adapter powered through a regular wall power outlet, and connected to the barrel connector on the Arduino, was also required to power the actuators. 
* RobotGeek Sensor Shield (RG-SENSHIELDV2): This shield provides 3-pin connector break out pins for each analog and digital input on the Arduino, giving each pin a direct line to the 5V power source and ground.  This shield was specifically used to ensure power to the linear actuators was regulated properly. 