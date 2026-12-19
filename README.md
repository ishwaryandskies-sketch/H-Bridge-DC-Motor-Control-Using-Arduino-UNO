H-Bridge DC Motor Control Using Arduino Uno

Project Overview

This project demonstrates bidirectional DC motor control using an L293D H-bridge motor driver and Arduino Uno. The motor direction is controlled using external digital input signals, allowing forward rotation, reverse rotation, braking, and coasting.

Objective

To configure an H-bridge motor driver IC to control the direction of a DC motor using external digital command lines.

Components Required

- Arduino Uno
- L293D H-Bridge Motor Driver IC
- DC Motor
- Breadboard
- Jumper Wires
- Mokxi Circuit Simulator

Working Principle

An H-bridge motor driver allows a DC motor to rotate in both forward and reverse directions by changing the polarity of the voltage supplied to the motor.

The L293D driver uses two digital input pins to control the motor direction and an enable pin to control the motor operation using PWM.

Circuit Connections

L293D Pin| Arduino / Connection
Pin 1 (EN12)| Digital Pin 9 (PWM)
Pin 2 (IN1)| Digital Pin 7
Pin 7 (IN2)| Digital Pin 8
Pin 3 (OUT1)| DC Motor Terminal 1
Pin 6 (OUT2)| DC Motor Terminal 2
Pin 16 (VSS)| 5V
Pin 8 (VS)| 5V
Pins 4, 5, 12, 13| GND

Motor Control Logic

IN1| IN2| Motor Operation
HIGH| LOW| Forward
LOW| HIGH| Reverse
LOW| LOW| Brake
HIGH| HIGH| Brake

When the enable pin is LOW, the motor enters the coasting state.

Implementation

1. Connect the L293D H-bridge driver to the Arduino Uno and DC motor.
2. Configure digital pins 7 and 8 as motor direction control inputs.
3. Configure digital pin 9 as the PWM enable pin.
4. Generate forward and reverse motor commands.
5. Implement braking and coasting operations.
6. Test motor operation at full and half PWM duty cycles.
7. Verify the motor response using the Serial Monitor.

Expected Output

The DC motor performs the following operations:

- Rotates in the forward direction.
- Stops using the braking command.
- Rotates in the reverse direction.
- Gradually slows down during coasting.
- Operates at half PWM duty cycle.

The Serial Monitor displays the corresponding motor-control commands.

Software Used

- Mokxi Circuit Simulator
- Arduino C/C++

Project link:  https://mokxi.com/p/nRJIuNbZcyJXB_j4?utm_source=share&utm_medium=link&ref=ST84lC_Q6K2p0vS7CRLiZft788btc6AFqjMkMH9LIQphjayONp3XhgA

Conclusion

The project demonstrates successful implementation of bidirectional DC motor control using an L293D H-bridge driver and Arduino Uno. It provides practical understanding of motor direction control, PWM speed control, braking, and coasting.

---
