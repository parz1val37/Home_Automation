# Gesture and Wi-Fi controlled fan and light

This ESP32 prototype switches a light (a 5mm red LED) and a fan (a small DC motor) from touchless hand gestures or a local web page. An APDS-9960 sensor detects hand swipes, the ESP32 hosts a Wi-Fi access point with a browser control panel, and a 1.3-inch OLED display shows the IP address alongside live status icons for both outputs.

![Assembled breadboard prototype showing the ESP32, OLED status screen, APDS-9960 sensor, glowing red LED, and DC motor](assets/Project_Image.jpg)

## How it works

The firmware in [main/main.ino](main/main.ino) runs an HTTP server and polls the APDS-9960 gesture sensor in a continuous loop. When a hand swipe or a web request changes an output, the ESP32 updates the GPIO pin and redraws the 128x64 SH1106 OLED display. The web page polls `/status` every second, so gesture changes appear in the browser without a manual reload.

| Hand gesture | Action |
|---|---|
| Swipe right | Turn light on |
| Swipe left | Turn light off |
| Swipe up | Turn fan on |
| Swipe down | Turn fan off |
| Near or far | Ignored (logged over serial) |

## Hardware components

| Component | Quantity | Notes |
|---|---|---|
| ESP32 development board | 1 | 30-pin DevKit V1 with CP2102 USB bridge and USB Type-C |
| APDS-9960 sensor module | 1 | I2C RGB and gesture sensor (3.3V logic only) |
| 1.3-inch OLED display | 1 | 128x64 resolution, I2C, SH1106 driver |
| 2N2222A NPN transistor | 1 | Low-side switch for the DC motor |
| DC toy motor | 1 | 3V to 6V motor used as the fan model |
| 1N4007 rectifier diode | 1 | Flyback diode across the motor terminals |
| 5mm red LED | 1 | Light indicator |
| 220 Ω resistor (1/4 W) | 1 | Current-limiting resistor for the red LED |
| 1 kΩ resistor (1/4 W) | 1 | Base resistor for the 2N2222A (1 kΩ in `main/main.ino` and the circuit diagram; 220 Ω in the report) |
| 5V external DC supply | 1 | Powers the DC motor separately from the ESP32 |
| Breadboard and jumper wires | As needed | Prototyping connections |

## Circuit and wiring

![Circuit diagram](assets/Circuit%20Diagram.png)

Both the APDS-9960 (`0x39`) and the SH1106 OLED (`0x3C`) share the ESP32 hardware I2C pins. Because [main/main.ino](main/main.ino) polls the sensor instead of using hardware interrupts, the `INT` and `VL` pins on the APDS-9960 are left unconnected.

| Part | Pin | Connects to |
|---|---|---|
| APDS-9960 | VCC | ESP32 `3V3` |
| APDS-9960 | GND | ESP32 `GND` |
| APDS-9960 | SDA | ESP32 `GPIO 21` |
| APDS-9960 | SCL | ESP32 `GPIO 22` |
| SH1106 OLED | VCC | ESP32 `3V3` |
| SH1106 OLED | GND | ESP32 `GND` |
| SH1106 OLED | SDA | ESP32 `GPIO 21` |
| SH1106 OLED | SCL | ESP32 `GPIO 22` |
| Red LED | Anode (+) | ESP32 `GPIO 26` through the 220 Ω resistor |
| Red LED | Cathode (-) | `GND` |
| 2N2222A (flat face toward you, E-B-C left to right) | Base (middle) | ESP32 `GPIO 27` through the 1 kΩ resistor |
| 2N2222A | Emitter (left) | `GND` |
| 2N2222A | Collector (right) | DC motor negative terminal and 1N4007 anode |
| DC motor and 1N4007 | Motor positive terminal and 1N4007 cathode (striped end) | External `+5V` supply |
| External 5V supply | Negative (-) | ESP32 `GND` |

Follow these wiring rules on the breadboard:

1. Power the APDS-9960 from `3.3V` only. Connecting it to `5V` can damage the sensor.
2. Connect the external 5V power supply ground to the ESP32 `GND` so the transistor base signal has a common reference.
3. Place the 1N4007 diode in reverse bias across the DC motor, with its silver stripe on the `+5V` side and the plain end on the transistor collector side. When the motor switches off, its coil generates a voltage spike that the diode absorbs before it can damage the 2N2222A or reset the ESP32.
4. Keep the I2C jumper wires short. Breadboard capacitance can corrupt signals at high speeds, so the firmware sets the bus clock to 100 kHz.

## Software setup and uploading

1. Install the Arduino IDE and add the `esp32` board package by Espressif Systems through the Boards Manager.
2. Open the Library Manager and install `U8g2` by oliver and `SparkFun APDS9960 RGB and Gesture Sensor`. The remaining headers (`Wire.h`, `WiFi.h`, `WebServer.h`) come with the ESP32 core.
3. Open [main/main.ino](main/main.ino) in the Arduino IDE. Keep the file inside the `main` directory because Arduino expects the sketch folder name to match the `.ino` filename.
4. Select your ESP32 board (such as `DOIT ESP32 DEVKIT V1` or `ESP32 Dev Module`) and the serial port, then upload the sketch.
5. Open the Serial Monitor at `115200` baud to confirm the sensor initialized and the Wi-Fi access point started.

To change the Wi-Fi credentials or pin assignments, edit `AP_SSID`, `AP_PASS`, `LIGHT_PIN`, `FAN_PIN`, `I2C_SDA`, or `I2C_SCL` at the top of [main/main.ino](main/main.ino).

## Using the controller

At startup, the ESP32 sets both outputs low, starts the I2C peripherals, and creates a standalone Wi-Fi access point:

- SSID: `ESP32FK`
- Password: `ECE2026FK`
- Address: `http://192.168.4.1`

The OLED displays `AP: 192.168.4.1` across the top, a bulb icon and status on the left, and a fan icon and status on the right.

For gesture control, hold your hand a few centimeters above the APDS-9960 and swipe right, left, up, or down in one smooth motion. For Wi-Fi control, connect a phone or computer to `ESP32FK` and open `http://192.168.4.1` in a browser.

The ESP32 exposes three HTTP routes on port 80:

- `GET /` returns the web control page.
- `GET /status` returns JSON in the form `{"light":false,"fan":false}`.
- `GET /set?device=light&state=1` (or `fan`, with `state` set to `1` or `on` to turn on, and `0` or `off` to turn off) changes the output, updates the OLED, and returns the updated JSON.

## Troubleshooting

| Symptom | What to check |
|---|---|
| Serial Monitor prints `ERROR: APDS-9960 init failed` | Check that the sensor receives `3.3V` and that `SDA` and `SCL` connect to `GPIO 21` and `GPIO 22`. The Wi-Fi web controller still starts when the sensor fails to initialize. |
| OLED screen stays blank | Confirm the module uses the `SH1106` controller rather than `SSD1306`, and verify `SDA` and `SCL` are not swapped. |
| ESP32 reboots when the fan turns on | Confirm the DC motor runs from the external 5V supply instead of the board's `3.3V` pin, verify the common ground wire, and check the 1N4007 diode orientation. |

## Safety notes and limitations

This breadboard circuit is a low-voltage demonstration and must not be wired to household AC mains or a real ceiling fan. Controlling an AC load requires proper isolation such as a mains-rated relay or triac driver built inside an enclosure.

The firmware drives the 2N2222A only on or off, so variable fan speed requires switching to PWM control and an appropriate driver circuit. Gesture recognition accuracy also varies with ambient lighting, hand distance, and swipe speed.

## Repository files

- [main/main.ino](main/main.ino): ESP32 firmware with gesture polling, OLED drawing, and the Wi-Fi web server
- [gesture_final.md](gesture_final.md): Hardware specification, bill of materials, and wiring rules
- [Gesture Control.pdf](Gesture%20Control.pdf): Project report (CA-2 Project, December 2026)
- [assets/Circuit Diagram.png](assets/Circuit%20Diagram.png): Circuit schematic
- [assets/Project_Image.jpg](assets/Project_Image.jpg): Photo of the working prototype

## Credits

Created at the Department of Computer Science and Engineering, Lovely Professional University (Phagwara, Punjab, India), by Md Sanaullah, Roshan Nishad, Piyush Dadhwal, and Raj Pandey, under the guidance of Dr. Sthitprajna Mishra (School of Computing and AI).