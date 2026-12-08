# Resources

## Firmware (MPLAB X Project)

[Download the final MPLAB X project (PIC_test_code.zip)](PIC_test_code.zip)

This is the final code running on the PIC18F57Q43 Curiosity Nano on my subsystem board. It was written in C and compiled with XC8 in MPLAB X.

What the code does:

- Reads the photoresistor voltage on RA0 with the ADC, averaging 16 samples per reading.
- Keeps track of the brightest and darkest readings it has seen and sets the day/night threshold halfway between them
- Once per second, sends either `TOD,DAY` or `TOD,NIGHT` to my teammate's hub board over UART1 at 9600 baud (TX on RC4 and RX on RC5, both on header J4).
- Prints the light reading, the current thresholds, and the message it sent to the USB serial port (UART5 through the Nano's debugger) so I could watch it on my laptop.
- Blinks the Nano's onboard LED (RF3) once per second as a heartbeat.
- Pressing SW1 (RB0) resets the calibration and prints "button pressed- calibration reset".


## 3D Printed Parts

My subsystem did not use any 3D printed parts, so there are no CAD files for this section.
