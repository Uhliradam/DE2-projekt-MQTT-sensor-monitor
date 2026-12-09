# DE2-projekt-MQTT-sensor-monitor
> MQTT Sensor Monitor using Raspberry Pi Pico W and MicroPython.

An IoT environmental monitoring system that measures temperature, humidity, and atmospheric pressure using a BME280 sensor and monitors the analog output voltage of an MQ-9 gas sensor. The measured data is transmitted via Wi-Fi to an Eclipse Mosquitto MQTT broker and visualized on a Node-RED Dashboard. An SH1106 OLED display provides two display modes for sensor measurements and lunar phases, which can be switched using a push button. The current lunar phase is calculated using time synchronized via NTP. An RGB LED indicates the Wi-Fi and MQTT connection status.


## Poster
<p align="center">
  <img src="images/Poster.png" alt="Project Poster" width="650">
</p>


## Video Demonstration
<p align="center">
  <a href="https://youtu.be/BJrvr8N4B9E">
    <img src="https://img.youtube.com/vi/BJrvr8N4B9E/maxresdefault.jpg" alt="Project Demonstration Video" width="650">
  </a>
</p>

<p align="center">
  <a href="https://youtu.be/BJrvr8N4B9E">▶ Watch the demonstration video on YouTube</a>
</p>


## Table of Contents
- [Overview](#overview)
- [Team](#team)
- [How It Works](#how-it-works)
- [Hardware](#hardware)
  - [Hardware Components (BOM)](#hardware-components-bom)
  - [Hardware Connections](#hardware-connections)
  - [Top-Level Block Diagram](#top-level-block-diagram)
  - [Electrical Schematic](#electrical-schematic)
  - [Physical Hardware Setup](#physical-hardware-setup)
- [Software](#software)
  - [Software Architecture](#software-architecture)
  - [Software Dependencies](#software-dependencies)
  - [Module Interfaces (API)](#module-interfaces-api)
  - [Software Block Diagram](#software-block-diagram)
  - [Software Flowchart](#software-flowchart)
  - [OLED Display Modes](#oled-display-modes)
    - [Sensor Measurement Mode](#sensor-measurement-mode)
    - [Lunar Phase Mode](#lunar-phase-mode)
  - [Timing and Concurrency](#timing-and-concurrency)
  - [Component Tests](#component-tests)
  - [Node-RED Dashboard](#node-red-dashboard)
- [Installation and Setup](#installation-and-setup)
- [Project Structure](#project-structure)
- [AI Usage](#ai-usage)
- [License](#license)
- [Related Documentation](#related-documentation)


## Overview

The MQTT Sensor Monitor is an IoT project designed to monitor environmental conditions using a Raspberry Pi Pico W and MicroPython.

The system measures temperature, humidity, and atmospheric pressure using a BME280 sensor and monitors the analog output voltage of an MQ-9 gas sensor. The collected data is transmitted over Wi-Fi to an Eclipse Mosquitto MQTT broker and visualized through a Node-RED Dashboard.

The SH1106 OLED display provides two display modes: environmental measurements and lunar phases. A push button allows the user to switch between these modes. The current lunar phase is calculated using time synchronized via NTP.

The project demonstrates:

- Environmental monitoring using a BME280 sensor
- Gas sensor output voltage monitoring using an MQ-9 sensor
- I2C communication between hardware components
- Analog signal acquisition using ADC
- GPIO-based input and output control
- Wireless communication via Wi-Fi
- MQTT protocol for transmitting sensor data
- Local visualization using an SH1106 OLED display
- Display mode switching using a push button
- Time synchronization using NTP
- Lunar phase calculation and visualization
- Real-time data visualization using Node-RED Dashboard
- Modular programming in MicroPython
- RGB LED indication of Wi-Fi and MQTT connection status


## Team

This project is developed by a team of four students as part of the BPC-DE2 (Digital Electronics 2) course at VUT FEKT in 2026.

| Team Member | Responsibilities |
|-------------|------------------|
| Jakub Křiva | Main Programming Designer |
| Adam Uhlíř | Repository Management & Documentation |
| Gabriel Novák | Scheme & Testbenches |
| Jakub Oselka | Presentation & Debugging |


## How It Works

The MQTT Sensor Monitor collects environmental data using BME280 and MQ-9 sensors connected to a Raspberry Pi Pico W. The measured values are transmitted over Wi-Fi to an Eclipse Mosquitto MQTT broker and visualized on a Node-RED Dashboard.

| Step | Action | Description |
|------|--------|-------------|
| 1 | System Startup | Raspberry Pi Pico W initializes the sensors, OLED display, RGB LED, push button, and Wi-Fi interface. |
| 2 | Wi-Fi Connection | The device connects to the configured Wi-Fi network. |
| 3 | Time Synchronization | After connecting to Wi-Fi, the device synchronizes its internal clock with UTC using NTP independently of MQTT communication. |
| 4 | MQTT Connection | The device establishes a connection with the MQTT broker and publishes its online status. |
| 5 | Sensor Measurement | The BME280 measures temperature, humidity, and atmospheric pressure, from which altitude is estimated. The analog output voltage of the MQ-9 sensor is measured using ADC. |
| 6 | Data Transmission | Sensor readings are published to the MQTT broker in JSON format at regular intervals. |
| 7 | Local Visualization | The SH1106 OLED display shows sensor measurements and Wi-Fi/MQTT connection status. |
| 8 | Display Mode Switching | The push button switches between the sensor measurement screen and the lunar phase screen. |
| 9 | Lunar Phase Calculation | The current lunar phase is estimated using the synchronized time and visualized on the OLED display. |
| 10 | RGB LED Status Indication | The RGB LED indicates connection status: green when both Wi-Fi and MQTT are connected, red when either connection is unavailable, and blinking yellow while connecting to Wi-Fi. |
| 11 | Data Visualization | The Node-RED Dashboard displays current measurements, historical graphs, and device status. |

The system uses asynchronous tasks to perform sensor measurements, display updates, network communication, and user input handling concurrently. It detects connection failures and automatically attempts to reconnect to the Wi-Fi network or MQTT broker.


## Hardware

The MQTT Sensor Monitor is based on the Raspberry Pi Pico W microcontroller. It uses a BME280 sensor to measure environmental conditions and an MQ-9 gas sensor to monitor its analog output voltage. The SH1106 OLED display provides local visualization of sensor measurements and lunar phases. A push button allows switching between display modes, while an RGB LED indicates the Wi-Fi and MQTT connection status. The measured data is transmitted via Wi-Fi to an Eclipse Mosquitto MQTT broker.


### Hardware Components (BOM)

| Component | Specification | Quantity | Description | Interface | Datasheet |
|---|---|---:|---|---|---|
| Raspberry Pi Pico W | RP2040 | 1 | Main microcontroller running MicroPython | GPIO, I2C, ADC, Wi-Fi | [View Datasheet](datasheets/raspberry_pi_pico_w.pdf) |
| BME280 Sensor | BME280 | 1 | Measures temperature, humidity, and atmospheric pressure | I2C | [View Datasheet](datasheets/bme280.pdf) |
| SH1106 OLED Display | 128 × 64 pixels | 1 | Displays sensor measurements, connection status, and lunar phases | I2C | [View Datasheet](datasheets/sh1106.pdf) |
| RGB LED Module | Common cathode | 1 | Indicates Wi-Fi and MQTT connection status using different colors | GPIO | — |
| MQ-9 Gas Sensor | MQ-9 | 1 | Provides an analog voltage in response to carbon monoxide and combustible gases | ADC | [View Datasheet](datasheets/mq9.pdf) |
| Push Button | Momentary push button | 1 | Switches between OLED display modes | GPIO | — |
| Resistor | 10 kΩ | 2 | Voltage divider for the MQ-9 analog output | Analog | — |
| Breadboard | Solderless | 1 | Provides hardware prototyping connections | — | — |
| Jumper Wires | Connecting wires | 17 | Connect individual hardware components | — | — |
| Wi-Fi Access Point | Wireless network | 1 | Provides wireless network connectivity | Wi-Fi | — |
| Computer | MQTT server | 1 | Hosts the Eclipse Mosquitto MQTT broker and Node-RED Dashboard | Wi-Fi / Ethernet | — |


### Hardware Connections

The BME280 sensor and SH1106 OLED display are connected to the Raspberry Pi Pico W using a shared I2C bus.

The pin assignments are shown below:

| Raspberry Pi Pico W | BME280 | SH1106 OLED | Function |
|---------------------|--------|-------------|----------|
| GP4 (Pin 6) | SDA | SDA (Pin 4) | I2C Data |
| GP5 (Pin 7) | SCL | SCK (Pin 3) | I2C Clock |
| 3V3(OUT) (Pin 36) | VIN (Pin 1) | VCC (Pin 2) | 3.3 V Power Supply |
| GND | GND (Pin 2) | GND (Pin 1) | Ground |

The RGB LED module is connected to three GPIO pins and indicates the Wi-Fi and MQTT connection status. The module includes built-in current-limiting resistors.

| Raspberry Pi Pico W | RGB LED | Function |
|---------------------|---------|----------|
| GP12 (Pin 16) | R (Red) | Red color control |
| GP13 (Pin 17) | G (Green) | Green color control |
| GP14 (Pin 19) | B (Blue) | Blue color control |
| GND | Common Cathode | Ground |

The RGB LED indicates the connection status as follows:

- Green: Wi-Fi and MQTT connections are established.
- Red: Wi-Fi or MQTT connection is unavailable.
- Blinking yellow: The system is attempting to establish or restore a Wi-Fi connection.

The push button is used to switch between the environmental measurement display and the lunar phase display. It is connected to GP15 using an internal pull-up resistor.

| Raspberry Pi Pico W | Push Button | Function |
|---------------------|-------------|----------|
| GP15 (Pin 20) | Terminal 1 | Display mode switching |
| GND | Terminal 2 | Ground |

The MQ-9 gas sensor is powered by a 5 V supply and connected to the analog input of the Raspberry Pi Pico W through a voltage divider.

| Raspberry Pi Pico W | MQ-9 | Function |
|---------------------|------|----------|
| GP26 (Pin 31) | A0 | Analog input (ADC0) through a voltage divider |
| VBUS (Pin 40) | VCC | 5 V Power Supply |
| GND | GND | Ground |
| Not connected | D0 | Unused digital output |

The voltage divider consists of two 10 kΩ resistors and reduces the analog output voltage by a factor of two. This protects the 3.3 V ADC input of the Raspberry Pi Pico W. The original sensor output voltage is reconstructed in the software using a correction factor of two.

The measured gas sensor output voltage is expressed in volts (V).

The detailed connections are illustrated in the electrical schematic below.


### Top-Level Block Diagram

![Top-Level Block Diagram](images/block_diagram.png)


### Electrical Schematic

The following schematic shows the detailed electrical connections and pin assignments of the Raspberry Pi Pico W, BME280 sensor, SH1106 OLED display, RGB LED module, push button, and MQ-9 gas sensor with a voltage divider consisting of two 10 kΩ resistors.

![Electrical Schematic](images/Electrical_Scheme_DE2.png)


### Physical Hardware Setup

The following image shows the final hardware setup of the MQTT Sensor Monitor, including the Raspberry Pi Pico W, BME280 sensor, SH1106 OLED display, RGB LED module, push button, and MQ-9 gas sensor with a voltage divider.

<p align="center">
  <img src="images/physical_setup.jpg" alt="Physical Hardware Setup" width="600">
</p>


## Software

The software is developed in MicroPython and handles environmental sensor measurements, gas sensor output voltage monitoring, Wi-Fi connectivity, MQTT communication, OLED display control, push button input, NTP time synchronization, lunar phase calculation, and RGB LED status indication.

The Raspberry Pi Pico W runs MicroPython version 3.15.2.


### Software Architecture

The software is divided into functional modules to simplify development, testing, and maintenance.

| Module | Description |
|--------|-------------|
| BME280 Driver | Handles I2C communication and reads temperature, humidity, atmospheric pressure, and estimated altitude. |
| MQ-9 Driver | Reads the analog output voltage using ADC and compensates for the voltage divider. |
| Wi-Fi Manager | Manages Wi-Fi connectivity, connection status, and automatic reconnection. |
| NTP Client | Synchronizes the internal clock using the Network Time Protocol. |
| Lunar Phase Calculator | Estimates the current lunar phase using the synchronized time. |
| SH1106 OLED Controller | Handles OLED display updates, sensor measurements, connection status, and lunar phase visualization. |
| MQTT Client | Publishes sensor measurements in JSON format and reports device status to the Eclipse Mosquitto MQTT broker. |
| RGB LED Controller | Controls RGB LED colors and blinking patterns based on Wi-Fi and MQTT connection status. |
| Button Handler | Handles push button input and switches between OLED display modes. |
| Main Application | Coordinates sensor measurements, communication, asynchronous tasks, and system operation. |
| Node-RED Dashboard | Visualizes received sensor measurements, historical data, and device status. |


### Software Dependencies

The MQTT Sensor Monitor is developed in MicroPython for the Raspberry Pi Pico W. The application uses built-in MicroPython modules and additional libraries for sensor communication, display control, time synchronization, lunar phase calculation, Wi-Fi connectivity, and MQTT communication.

| Library / Module | Description |
|---|---|
| `machine` | Provides access to GPIO pins, the I2C interface, and ADC for analog sensor measurements. |
| `asyncio` / `uasyncio` | Manages concurrent tasks and asynchronous system operation. |
| `network` | Provides Wi-Fi connectivity through the Raspberry Pi Pico W wireless interface. |
| `rp2` | Provides Raspberry Pi RP2-specific functionality. |
| `json` | Encodes sensor measurements into JSON messages for MQTT transmission. |
| `math` | Provides mathematical functions for lunar phase calculation and visualization. |
| `ntptime` | Synchronizes the internal clock using NTP. |
| `time` | Provides time-related functions and timestamps. |
| `utime` | Provides timing functions used by the OLED display driver. |
| `framebuf` | Provides framebuffer operations for OLED text and graphics rendering. |
| `gc` | Provides garbage collection and memory management. |
| `umqtt.simple` | Implements the MQTT client used to communicate with the Eclipse Mosquitto broker. |
| [`bme280.py`](software/bme280.py) | Driver for reading temperature, humidity, atmospheric pressure, and estimated altitude from the BME280 sensor. |
| [`sh1106.py`](software/sh1106.py) | Driver for controlling the SH1106 OLED display over I2C. |
| [`wifi_utils.py`](software/wifi_utils.py) | Provides helper functions for establishing and managing Wi-Fi connections. |

The application also uses `config.py` for Wi-Fi credentials and MQTT broker configuration. An example configuration is available in [`config_example.py`](software/config_example.py).


### Module Interfaces (API)

The software uses separate modules for sensor measurements, OLED display control, and Wi-Fi connectivity. Each module provides functions that can be reused by the main application and individual component tests.

| Module | Main Functions / Methods | Description |
|---|---|---|
| [`bme280.py`](software/bme280.py) | `BME280(i2c)`, `temperature()`, `humidity()`, `pressure()`, `altitude()` | Initializes the BME280 sensor, reads environmental measurements, and estimates altitude. |
| [`bme280.py`](software/bme280.py) | `read_values()` | Returns temperature, humidity, pressure, and estimated altitude as a tuple. |
| [`sh1106.py`](software/sh1106.py) | `SH1106_I2C(i2c)`, `text()`, `fill()`, `pixel()` | Initializes the OLED display and draws text or graphics in the display buffer. |
| [`sh1106.py`](software/sh1106.py) | `show()`, `contrast()`, `poweron()`, `poweroff()` | Updates the display, adjusts brightness, and controls its power state. |
| [`wifi_utils.py`](software/wifi_utils.py) | `connect()`, `connect_async()` | Establishes a Wi-Fi connection using synchronous or asynchronous operation. |
| [`wifi_utils.py`](software/wifi_utils.py) | `disconnect()`, `print_status()` | Disconnects the Wi-Fi interface and displays connection status information. |
| [`main.py`](software/main.py) | Main Application | Coordinates environmental measurements, gas sensor output voltage monitoring, OLED display modes, RGB LED control, push button input, Wi-Fi connectivity, NTP synchronization, lunar phase calculation, and MQTT communication. Detailed documentation is available in the [Software README](software/README.md). |

The BME280 sensor and SH1106 OLED display communicate through the shared I2C interface using GPIO 4 (SDA) and GPIO 5 (SCL).

The RGB LED is controlled directly through GPIO 12, GPIO 13, and GPIO 14 using the MicroPython `machine.Pin` interface.

The push button is connected to GPIO 15 and uses an internal pull-up resistor.

The MQ-9 analog output voltage is measured through GPIO 26 (ADC0) using the MicroPython `machine.ADC` interface.

Individual hardware modules can be verified using the standalone test programs described in the [Component Tests Documentation](software/tests/README.md).


### Software Block Diagram

The following diagram illustrates the main software modules and their interactions within the MQTT Sensor Monitor.

![Software Block Diagram](images/software_block_diagram.png)


### Software Flowchart

The flowchart illustrates the program execution, system initialization, asynchronous tasks, and application control flow.

<p align="center">
  <img src="images/software_flowchart.svg" alt="Software Flowchart" width="800">
</p>


### OLED Display Modes

The SH1106 OLED display provides two display modes that can be switched using the push button.

#### Sensor Measurement Mode

This mode displays the current environmental measurements, gas sensor output voltage, and Wi-Fi and MQTT connection status.

The displayed values include:

- Temperature (°C)
- Relative humidity (%)
- Atmospheric pressure (hPa)
- Estimated altitude (m)
- Gas sensor output voltage (V)
- Wi-Fi and MQTT connection status

<p align="center">
<img src="images/oled_sensor_screen.jpg" alt="Sensor Measurement Mode" width="300">
</p>

#### Lunar Phase Mode

This mode displays a graphical representation of the current lunar phase. The lunar phase is estimated using the current UTC time synchronized via NTP.

If time synchronization has not yet been completed, the display shows a waiting message.

<p align="center">
<img src="images/oled_moon_screen.jpg" alt="Lunar Phase Mode" width="300">
</p>

The user can switch between both display modes by pressing the push button connected to GPIO 15.


### Timing and Concurrency

The application uses MicroPython `asyncio` to execute seven concurrent tasks. Each task handles a specific system function and uses asynchronous delays to allow other tasks to execute.

| Task | Interval | Description |
|------|----------|-------------|
| Sensor Measurement | 5 s | Reads environmental measurements from the BME280 and analog output voltage from the MQ-9 sensor. |
| OLED Display Update | 1 s | Updates the active display mode with current information. |
| Wi-Fi Monitoring | 5 s | Monitors Wi-Fi connectivity and handles reconnection. |
| MQTT Publishing | 45 s | Publishes sensor measurements to the MQTT broker in JSON format. |
| RGB LED Control | 0.5 s | Updates connection status indication and blinking patterns. |
| Push Button Monitoring | 30 ms | Detects button presses and switches between OLED display modes. |
| NTP Synchronization | 5 s (retry) | Attempts to synchronize the internal clock until successful. |

The tasks are executed concurrently using `asyncio.gather()`, allowing sensor measurements, display updates, network communication, and user input to operate within a single application.

Sensor measurements are performed every 5 seconds, while MQTT messages are published every 45 seconds to reduce unnecessary network traffic.

The MQTT client uses a keepalive interval of 90 seconds and a connection timeout of 3 seconds. When Wi-Fi is unavailable, the MQTT task checks the connection status every second.

NTP synchronization is performed once after establishing a Wi-Fi connection and is retried every 5 seconds until successful.


### Component Tests

Individual hardware components were verified independently using standalone test programs before running the complete application.

| Component | Test Program | Description | Status |
|---|---|---|---|
| BME280 | [`bme280_test.py`](software/tests/bme280_test.py) | Verifies environmental sensor measurements and I2C communication. | PASS |
| SH1106 OLED | [`sh1106_test.py`](software/tests/sh1106_test.py) | Verifies display functionality and graphical rendering. | PASS |
| RGB LED | [`rgb_test.py`](software/tests/rgb_test.py) | Verifies individual colors and blinking functionality. | PASS |
| Push Button | [`button_test.py`](software/tests/button_test.py) | Verifies button press and release detection. | PASS |
| MQ-9 | [`mq9_test.py`](software/tests/mq9_test.py) | Verifies analog voltage measurements using the ADC interface. | PASS |

All individual component tests were completed successfully. The complete system was also tested to verify the correct operation of the integrated hardware and software.

Detailed test procedures, hardware configurations, expected results, and verification results are available in the [Component Tests Documentation](software/tests/README.md).


### Node-RED Dashboard

The project uses Node-RED Dashboard 2.0 to visualize sensor measurements received from the Raspberry Pi Pico W through the Eclipse Mosquitto MQTT broker.

The dashboard provides:

- Current temperature (°C)
- Relative humidity (%)
- Atmospheric pressure (hPa)
- MQ-9 gas sensor output voltage (V)
- Historical charts of sensor measurements from the last hour
- Device connection status

The dashboard is accessible through a web browser at:

[http://localhost:1880/dashboard/sensor](http://localhost:1880/dashboard/sensor)

![Node-RED Dashboard](images/dashboard.png)

Detailed configuration, application architecture, and installation instructions are available in the [Dashboard Documentation](dashboard/README.md).


## Installation and Setup

The following instructions describe how to configure and run the complete MQTT Sensor Monitor on a Linux-based computer.


### Prerequisites

Before starting the system, ensure that the following requirements are met:

- All hardware components are connected according to the electrical schematic.
- MicroPython is installed on the Raspberry Pi Pico W.
- Thonny IDE is installed.
- The required MicroPython libraries are available, including `umqtt.simple`.
- Eclipse Mosquitto is installed and configured to accept MQTT connections from the Raspberry Pi Pico W.
- Node.js, Node-RED, and Node-RED Dashboard 2.0 are installed.
- The provided `flows.json` configuration is imported and deployed in Node-RED.

Detailed Node-RED installation and configuration instructions are available in the [Dashboard Documentation](dashboard/README.md).

### 1. Prepare the Raspberry Pi Pico W

Upload the following files from the `software/` directory to the Raspberry Pi Pico W using Thonny:

- `main.py`
- `bme280.py`
- `sh1106.py`
- `wifi_utils.py`

Create a `config.py` file using the provided [`config_example.py`](software/config_example.py) template.

### 2. Configure the Network

Connect the computer and Raspberry Pi Pico W to the same 2.4 GHz Wi-Fi hotspot. Do not use eduroam.

Find the IP address of the computer:

```bash
hostname -I
```

Configure the Wi-Fi credentials and MQTT broker address in `config.py`:

```python
SSID = "your_wifi_name"
PSWD = "your_wifi_password"
MQTT_BROKER = "your_computer_ip"
```

Upload the configured `config.py` file to the Raspberry Pi Pico W.

The `config.py` file is excluded from Git using `.gitignore` to prevent publishing private Wi-Fi credentials.

### 3. Start the MQTT Broker

Start the Eclipse Mosquitto service:

```bash
sudo systemctl start mosquitto
```

Verify that the service is running:

```bash
systemctl is-active mosquitto
```

The expected output is:

```text
active
```

### 4. Start Node-RED

Open a new terminal and run:

```bash
node-red
```

Keep the terminal open while the system is running.

### 5. Start the Main Application

Run `main.py` on the Raspberry Pi Pico W using Thonny.

Wait until the RGB LED turns green, indicating that both Wi-Fi and MQTT connections have been successfully established.

The OLED display should show the current sensor measurements and connection status.

### 6. Open the Node-RED Dashboard

Open the following address in a web browser:

[http://localhost:1880/dashboard](http://localhost:1880/dashboard)

The dashboard displays current sensor measurements, historical data, and device connection status.


### 7. Verify MQTT Communication

To verify that the MQTT broker is receiving messages from the Raspberry Pi Pico W, open another terminal and run:

```bash
mosquitto_sub -h localhost -t 'de2/#' -v
```

Incoming MQTT messages should appear in the terminal.

The system is now ready for operation.


## Project Structure

```text
DE2-projekt-MQTT-sensor-monitor/
├── dashboard/
│   ├── README.md
│   └── flows.json
├── datasheets/
│   ├── bme280.pdf
│   ├── mq9.pdf
│   ├── raspberry_pi_pico_w.pdf
│   └── sh1106.pdf
├── images/
│   ├── Electrical_Scheme_DE2.png
│   ├── Poster.png
│   ├── block_diagram.png
│   ├── dashboard.png
│   ├── oled_moon_screen.jpg
│   ├── oled_sensor_screen.jpg
│   ├── physical_setup.jpg
│   ├── software_block_diagram.png
│   └── software_flowchart.svg
├── software/
│   ├── tests/
│   │   ├── README.md
│   │   ├── bme280_test.py
│   │   ├── button_test.py
│   │   ├── mq9_test.py
│   │   ├── rgb_test.py
│   │   └── sh1106_test.py
│   ├── README.md
│   ├── bme280.py
│   ├── config_example.py
│   ├── main.py
│   ├── sh1106.py
│   └── wifi_utils.py
├── .gitignore
├── LICENSE
└── README.md
```

## AI Usage

Artificial intelligence tools (ChatGPT and Claude) were used to assist with software development, debugging, technical documentation, and language corrections.

All AI-generated suggestions were reviewed by the project team. The team takes full responsibility for the final implementation, testing, and documentation.


## License
This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for more details.


## Related Documentation
- [Main Application Documentation](software/README.md)
- [Component Tests Documentation](software/tests/README.md)
- [Node-RED Dashboard Documentation](dashboard/README.md)




