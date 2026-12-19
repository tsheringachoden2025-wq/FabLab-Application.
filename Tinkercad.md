# TINKERCAD ͙͘͡★

I initially started working on the simulation using Wokwi, but later switched to Tinkercad because the L293D motor driver was not available in the simulator. With the help of ChatGPT and guidance from a senior, I was able to build a working simulation using the available electronic components.

I connected the components, completed the required wiring and implemented the code to control the motor and LED. Through this process, I learned more about how different electronic components work together and how programming can be used to control the movement of a motor. Although I faced a few challenges while setting up the connections and getting the simulation to work as intended, I was able to troubleshoot them and gradually improve the result. This gave me a better understanding of the electronic side of my wind-up toy project and helped me explore how I could represent its movement through a digital simulation.
## Components Used in the Simulation 𖦹°·𓇼

The following electronic components were assembled to create the Tinkercad simulation:

- 1 Arduino Uno R3
- 1 L293D Motor Driver
- 2 Servo Motors
- 1 DC Motor
- 1 LED Bulb
- 1 220-ohm Resistor
- 1 Push Button
- 1 Breadboard
(shown in the image below)
⤷ <img width="960" height="600" alt="Screenshot 2026-12-18 143638" src="https://github.com/user-attachments/assets/cba28ee1-156f-457e-bfad-c605a3b87e44" />
## Connecting the Components and Wiring 𖦹°·𓇼

The first step was to connect the Arduino Uno R3 to the breadboard using jumper wires to establish the power and ground connections. I then placed the L293D motor driver in the middle of the breadboard, making sure that it was positioned correctly across the centre gap.

After placing the motor driver, I connected its pins to the Arduino Uno R3 according to the required wiring configuration. I also connected the DC motor to the output pins of the L293D. This setup allowed the Arduino to send signals to the motor driver, which then controlled the movement of the DC motor.

This step was important because it established the main motor-control circuit for my simulation and helped me understand how the Arduino, motor driver and DC motor work together.
⤷ <img width="694" height="373" alt="Screenshot 2026-12-18 153448" src="https://github.com/user-attachments/assets/2b80a0ae-9c52-4627-8163-30cacc16bdd7" />
## Connecting the Push Button 𖦹°·𓇼

The next step was connecting the push button to the Arduino Uno R3 and the breadboard using jumper wires. I connected one side of the push button to digital pin 2 of the Arduino and the other side to GND. The button acts as an input device, allowing me to control when the motor starts running.

I used the `INPUT_PULLUP` function in the Arduino code to detect when the button is pressed. This allowed the Arduino to receive the input signal and activate the motor accordingly. Through this step, I learned how a simple push button can be used to control the operation of an electronic circuit.
⤷ <img width="719" height="407" alt="Screenshot 2026-12-18 153643" src="https://github.com/user-attachments/assets/fcf999d7-83dc-404c-8146-165d9eef177e" />
## Connecting the LED Light 𖦹°·𓇼

The next step was connecting the LED light to the Arduino Uno R3 and the breadboard. I connected the longer leg (positive) of the LED to digital pin 3 of the Arduino through a 220-ohm resistor, while the shorter leg (negative) was connected to GND.

The purpose of adding the LED was to create a visual indicator that lights up whenever the DC motor is running. Using the Arduino code, I programmed the LED to turn on when the motor is active and turn off once the motor stops. This helped make the simulation easier to understand by showing when the toy's movement mechanism was operating.
⤷ <img width="722" height="398" alt="Screenshot 2026-12-18 154101" src="https://github.com/user-attachments/assets/b1720669-0048-431a-b745-39afe780b9f8" />
## Connecting the Servo Motors 𖦹°·𓇼

The next step was connecting the two servo motors to the Arduino Uno R3 and the breadboard. I decided to use servo motors as placeholders to represent the wheels of my wind-up toy because they could help demonstrate the movement of the wheels in the simulation.

Each servo motor was connected using three wires: power (5V), ground (GND) and a signal wire connected to a digital pin on the Arduino. Once connected, the servo motors could receive instructions from the Arduino through the programmed code to demonstrate their movement.

I included these motors to make the simulation more representative of my actual toy design and to provide a visual demonstration of how the wheels would move when the toy is activated.
⤷ <img width="704" height="436" alt="Screenshot 2026-12-18 155725" src="https://github.com/user-attachments/assets/82b9b9c1-b55d-44b9-9201-e2491eb5cc96" />
## Tinkercad Simulation

You can view and interact with my completed Tinkercad simulation using the link below:

[Click here to view my Tinkercad simulation](https://www.tinkercad.com/things/elfS2J3HTBo-fablab-application?sharecode=dZULRbHdpeUGbZFmMD6WJw2hW1-SriOaZQs2-iQlZJ4)
## Conclusionᯓ★

After assembling all the components, completing the wiring and uploading the code, I was able to create a working simulation of my wind-up toy using Tinkercad. Although it is not an exact representation of the mechanical wind-up mechanism, it demonstrates the basic movement and electronic control of the toy. This simulation helped me understand the relationship between hardware and programming while giving me a starting point for developing my actual prototype.




