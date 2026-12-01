Automatic Light Control Using LDR Sensor

1. Project Overview

This project is an automatic light control system using an LDR (Light Dependent Resistor) sensor and Arduino Uno.

The system detects the surrounding light intensity and automatically controls an LED.

2. Components Used

- Arduino Uno
- LDR sensor module (Wokwi simulation)
- LED
- 220Ω resistor

3. Working Principle

The LDR sensor detects the surrounding light intensity and sends an analog signal to Arduino.

- In darkness, the LED turns ON.
- In bright light, the LED turns OFF.

The Arduino reads the sensor every 500 milliseconds.

4. Pin Connections

Component| Arduino Pin
LDR VCC| 5V
LDR GND| GND
LDR AO| A0
LED positive| D9 through 220Ω resistor
LED negative| GND

5. Software Used

- Arduino C++
- Wokwi Online Simulator

6. Expected Output

The LED automatically responds to changes in light intensity.

7. How to Run

1. Open the project in Wokwi.
2. Start the simulation.
3. Change the LDR light intensity.
4. Observe the sensor readings in Serial Monitor.
5. Verify the LED response.

8. Project Outcome

Successfully simulated an automatic light control system using an LDR sensor and Arduino Uno.
