# Arduino-UNO-Light-Sensor-Based-Automatic-Night-Light

# Light Sensor-Based Automatic Night Light Using Arduino UNO

## 1. Project Overview

This project demonstrates how to create an automatic night light using an Arduino UNO and a light sensor (LDR). The system detects the surrounding light intensity and automatically switches an LED ON when the environment becomes dark and OFF when sufficient light is available.

The project helps understand analog input, digital output, sensor interfacing, conditional statements, and basic automation using Arduino.

## 2. Problem Statement

How can we automatically control an LED based on the surrounding light intensity?

This project uses an Arduino UNO with a light sensor to detect the brightness of the environment. When the detected light level falls below a predefined threshold, the LED turns ON. Otherwise, the LED remains OFF.

## 3. Components Required

- Arduino UNO
- Light Sensor (LDR)
- LED
- 220Ω Current-limiting resistor
- 10kΩ Resistor
- Breadboard
- Jumper wires

## 4. Technologies Used

- Hardware: Arduino UNO, LDR, LED
- Programming Language: C/C++ (Arduino)
- Platform: Arduino IDE / Online Arduino Simulator
- Concepts: Analog Input, Digital Output, Sensor Interfacing, Conditional Statements, Automatic Light Control

## 5. Circuit Connections

| Component | Arduino Pin |
| --- | --- |
| LDR Sensor Output | Analog Pin A0 |
| LED Positive (Anode) | Digital Pin 9 |
| LED Negative (Cathode) | GND (through 220Ω resistor) |
| LDR Voltage Divider | 5V and GND |

Note: The LDR should be connected with a 10kΩ resistor to form a voltage divider. The sensor output is connected to analog pin A0.

## 6. Implementation

### Arduino Code

cpp

```cpp
const int SENSOR = A0;
const int LED = 9;

void setup() {
  Serial.begin(9600);
  pinMode(LED, OUTPUT);
}

void loop() {
  int light = analogRead(SENSOR);  // more light = higher
  Serial.println(light);

  if (light < 400) {
    digitalWrite(LED, HIGH);  // dark: night light on
  } else {
    digitalWrite(LED, LOW);
  }
  delay(100);
}
```

### Working Principle

- `analogRead()` reads the light intensity from the sensor connected to analog pin A0.
- The sensor produces analog values ranging from 0 to 1023.
- `Serial.println()` displays the detected light value in the Serial Monitor.
- The `if` condition checks whether the light value is below 400.
- If the light value is below 400, the LED turns ON.
- If the light value is 400 or above, the LED turns OFF.
- `delay(100)` introduces a 100-millisecond delay between readings.

## 7. Challenges Faced

- Understanding how an LDR detects surrounding light intensity.
- Connecting the LDR and resistor correctly to form a voltage divider.
- Understanding analog input values and their range.
- Selecting an appropriate threshold value for detecting darkness.
- Controlling the LED based on sensor readings.
- Verifying sensor values using the Serial Monitor or simulator.

## 8. Result

The Arduino UNO successfully detects the surrounding light intensity using an LDR sensor.

When the light intensity falls below the threshold value of 400, the LED automatically turns ON. When the light intensity reaches 400 or above, the LED turns OFF.

Thus, the project demonstrates an automatic night light system that responds to changes in environmental brightness.

## 9. What I Learned

- Understanding Arduino UNO analog and digital pins.
- Interfacing an LDR sensor with Arduino.
- Reading analog sensor values using `analogRead()`.
- Controlling an LED using `digitalWrite()`.
- Implementing conditional statements (`if-else`).
- Monitoring sensor readings using the Serial Monitor.
- Developing a basic automatic lighting system.

## 10. Future Improvements

- Adjust the light detection threshold using a potentiometer.
- Add multiple LEDs for better illumination.
- Implement automatic brightness control.
- Use an LCD display to show light intensity.
- Develop a smart street lighting system using LDR sensors.
- Add an adjustable delay and sensitivity control.

