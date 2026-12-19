## CODE 𓂃۶ৎ

The code I used for my simulation was generated with the help of ChatGPT, with guidance from one of the seniors. Since I had not learned Arduino programming or HTML at that point, I provided ChatGPT with a prompt explaining how I wanted my simulation to work.

The prompt I used was:

> "Write a complete Arduino code for my Tinkercad wind-up toy simulation using an Arduino Uno, L293D, DC motor, two servo motors, pushbutton and LED. When the simulation starts, all motors must remain still. Each button press should add 25 energy points (maximum 100), activate both servos to represent the hidden wheels, start the DC motor and turn on the LED. As energy gradually decreases, the DC motor should slow down and the servos should reduce their movement speed. When energy reaches zero, all motors should stop and the LED should turn off. Use my existing pin connections (button D2, LED D3, L293D enable D5, inputs D8 and D9, and servos D10 and D11), use millis() instead of long delays, prevent unwanted startup movement, and make the code fully compatible with Tinkercad Circuits. Explain any limitations of standard positional servos."

Using this prompt, I was able to generate the code needed for my simulation. With the help of a senior, I made sure the code worked with my existing connections and adjusted it to achieve the movement I wanted. This process also helped me understand how programming controls the different electronic components in my project.
## Key Concepts Used in the Code 𖦹°·𓇼

The code is structured around several key concepts that help control the different components of my wind-up toy simulation.

1. **Input and Output Management:** The code defines pins for the push button and LED, allowing the user to interact with the simulation and receive visual feedback.

2. **Servo Control:** It uses servo motors to represent the toy's hidden wheels. Their positions are adjusted according to the remaining energy to create movement.

3. **Energy Management:** The code keeps track of the toy's energy level. Each button press adds 25 energy points, up to a maximum of 100. As the energy decreases, the toy gradually slows down.

4. **Timing Control:** The code uses `millis()` to manage timing without relying on long delays. This helps control the speed of the motor, servo movements and energy reduction while keeping the simulation responsive.

## Code Structure 𖦹°·𓇼

The code is organized into two main functions: `setup()` and `loop()`. Each function has a specific role in making the simulation work.

- **Setup Function (`setup()`):** This function runs once when the simulation starts. It initializes the input and output pins, sets the initial states of the components and attaches the servo motors to the Arduino.

- **Loop Function (`loop()`):** This function runs continuously while the simulation is active. It checks for button presses, manages the energy levels and controls the DC motor, servo motors and LED according to the remaining energy.

Together, these two functions allow the simulation to respond to button presses and control the toy's movement.
### Initialization and Setup 𖦹°·𓇼

The initialization section of the code is responsible for preparing the Arduino and setting up the different components before the simulation begins.

```cpp
void setup() {
  pinMode(buttonPin, INPUT_PULLUP);
  pinMode(ledPin, OUTPUT);
  pinMode(enablePin, OUTPUT);
  pinMode(input1, OUTPUT);
  pinMode(input2, OUTPUT);

  leftWheel.attach(10);
  rightWheel.attach(11);

  leftWheel.write(90);
  rightWheel.write(90);

  digitalWrite(input1, HIGH);
  digitalWrite(input2, LOW);
}
### Main Loop and Energy Management

The main loop of the code handles user input, manages the energy level and controls the movement of the motors.

```cpp
void loop() {
  // Press button to wind the toy
  if (digitalRead(buttonPin) == LOW) {
    energy = min(energy + 25, 100);
    delay(250);
  }

  // Run toy while energy remains
  if (energy > 0) {
    digitalWrite(ledPin, HIGH);

    int motorSpeed = map(energy, 1, 100, 70, 230);
    analogWrite(enablePin, motorSpeed);

    // Move both servo motors
    if (millis() - previousServoTime >= 30) {
      servoPosition += servoDirection * 5;

      if (servoPosition >= 120) {
        servoPosition = 120;
        servoDirection = -1;
      }

      if (servoPosition <= 60) {
        servoPosition = 60;
        servoDirection = 1;
      }

      leftWheel.write(servoPosition);
      rightWheel.write(180 - servoPosition);

      previousServoTime = millis();
    }

    // Gradually use stored energy
    if (millis() - previousTime >= 150) {
      energy--;
      previousTime = millis();
    }
  } else {
    // Stop the DC motor and reset the servos
    analogWrite(enablePin, 0);
    leftWheel.write(90);
    rightWheel.write(90);
    digitalWrite(ledPin, LOW);
  }
}

**A small note:** The servo motors in this simulation move back and forth rather than rotating continuously like actual wheels. Also, I used `delay(250)` in the code to prevent the button from registering multiple presses too quickly. Although I originally wanted to use only `millis()` for timing, this small delay was included for button control. 
# THANK YOU 𖦹°·𓇼

