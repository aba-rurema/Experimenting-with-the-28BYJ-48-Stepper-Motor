Experimenting with the 28BYJ-48 Stepper Motor
 Hardware Components Used

Arduino Uno (microcontroller board)

28BYJ-48 Stepper Motor

ULN2003 Stepper Motor Driver Module

Male-to-Female Jumper Wires

USB Cable (to power and program the Arduino)


 Wiring Setup
Connections between ULN2003 Driver and Arduino
ULN2003 Pin	Arduino Pin	Function
IN1	8	Controls coil 1
IN2	9	Controls coil 2
IN3	10	Controls coil 3
IN4	11	Controls coil 4
VCC	5V	Power supply
GND	GND	Ground
Stepper Motor to ULN2003 Module
Stepper Motor Wire Color	ULN2003 Pin	Function
Blue	IN1	Coil 1
Pink	IN2	Coil 2
Yellow	IN3	Coil 3
Orange	IN4	Coil 4
Red	VCC (5V)	Common wire
 Power

The ULN2003 module and stepper motor are powered by the Arduino 5V output through the VCC pin.
If you are using an external power supply, connect the grounds together (Arduino GND ↔ external power GND).

Notes

The red wire of the motor is the common 5V line for all coils.

Always connect GND between the Arduino and the ULN2003 module.

If the motor rotates in the wrong direction, simply reverse the step sequence in your code or switch the coil input order.
