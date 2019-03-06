**Goal:** Our goal is to create a robot/device that can function as a spotter for the user during weight training. Ideally, this system would mimic the motions of a human spotter while the user is bench pressing.  This purpose of this system is to assist someone who is bench pressing to ensure the users safety. 

**Features:**

Base Features: 
* Emergency response system, uses electronic actuator with pressure sensors that the user can trigger for spotter to activate.
* Emergency bypass button, when the button is depressed the actuator automatically lifts.   
* Activation buzzer, buzzes when pressure sensor or emergency bypass button is pressed or triggered.

Optional Features: 
* Acceleration detection system, uses an accelerator to measure the speed at which the lifter is moving to detect muscle fatigue and a slowing pace.
* Ultrasonic sensor position detector, this would mimic the actual motion of having a spotter, sensor would be at end of actuator facing up at the bar to determine change in distance which would move up or down the attuator in relation to bar position. 
* Reed switch to indicated when the user has started bench pressing, starts whole system.

**Plan:**

_Within 4 weeks:_
General research relating to our base and optional sensor systems and code.  We will need to verify the basic code required for each of our sensors works individually with the Arduino. 

Danielle: Research how electronic actuator functions in relation to the code. Figure out how to measure specific distances or points/lengths on the actuator. Figure out whether I can get the actuator to move incrementally or smoothly relating to the movement of the lifter. Determine how to affect the speed of the actuator. Figure out how stress and loads plays into actuator operation. 

Matt: Create system where an accelerometer triggers a buzzer during a long period of no movement or with rapid downward movement.

Sean: Use ultrasonic sensor to determine its distance from an object. Determine an acceptable distance range to follow the bar.

_4-8 Weeks:_ The rest of these tasks will be completed as a group. 

Generally, at this point we will be combining the systems that we've worked on individually. Figure out how to activate the actuator when either pressure sensor is triggered.  Figure out how the actuator position can be controlled by the ultrasonic sensor and the accelerometer.  Figure out how the emergency button will trigger the actuator. Figure out how many of each sensor is necessary.

