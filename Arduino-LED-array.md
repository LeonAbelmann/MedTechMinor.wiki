# Preparation
Make sure you watched the soldering and multimeter videos! 

In addition you will need to install the Arduino IDE to be able to program the Arduino Giga we will provide you. Follow [these instructions](https://docs.arduino.cc/software/ide-v2/tutorials/getting-started/ide-v2-downloading-and-installing/). 

# Connecting LEDs
You can connect LEDs to the digital ports 2-7 (PWM) of the Arduino. These ports however can supply a voltage of 3.3V, which will blow up the LED. Since the LED can handle a current around 20 mA, you should use a resistor in series, see diagram below. 

<img width="222" height="307" alt="image" src="https://github.com/user-attachments/assets/76a4c70e-1ce7-400b-b031-baa2f47b6a80" />

To calculate the value of the resistor, you need to read the voltage from the Voltage-Current curve below.

<img width="490" height="363" alt="image" src="https://github.com/user-attachments/assets/51934e08-9487-4f29-bb7a-9f60936c2139" />

Calculate the resistor, and check with the staff if the value is correct. 

Assemble the circuit on the LED board. Note that the LEDs have a positive and negative side: the long wire is the positive side... 


 
