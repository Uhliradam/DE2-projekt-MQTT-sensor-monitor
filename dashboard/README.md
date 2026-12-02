# Node-RED Dashboard

## Overview

The Node-RED dashboard provides a web-based interface for monitoring environmental measurements and gas sensor output voltage received from the Raspberry Pi Pico W through the MQTT broker.

The dashboard displays current temperature, relative humidity, atmospheric pressure, MQ-9 output voltage, historical data, and device connection status.

The complete Node-RED flow configuration is available in [flows.json](flows.json).


## Software Dependencies

| Software / Package | Description |
|---|---|
| Node.js | Runtime environment required by Node-RED. |
| Node-RED | Flow-based programming environment for processing MQTT messages. |
| @flowfuse/node-red-dashboard | Dashboard 2.0 package for web-based data visualization. |
| Eclipse Mosquitto | MQTT broker responsible for message distribution. |


## Dashboard Features

| Feature | Description |
|---|---|
| Temperature | Current temperature displayed using a gauge. |
| Humidity | Current relative humidity displayed using a gauge. |
| Atmospheric Pressure | Current atmospheric pressure displayed using a gauge. |
| Gas Sensor Voltage | Current MQ-9 output voltage displayed using a gauge. |
| Historical Data | Line charts displaying temperature, humidity, pressure, and gas sensor voltage over the last hour. |
| Device Status | Online or offline indication of the Raspberry Pi Pico W. |
| Responsive Layout | Dashboard layout adapts to different screen sizes. |


## Application Architecture

The dashboard receives MQTT messages from the Mosquitto broker and processes them using Node-RED nodes.

The data processing sequence is:

1. The Raspberry Pi Pico W publishes sensor measurements to the MQTT broker.
2. An MQTT input node receives and parses the JSON message.
3. A function node separates the individual sensor measurements.
4. The measurements are forwarded to the corresponding dashboard widgets.
5. Gauges display current measurements.
6. Line charts display historical measurements.
7. A separate MQTT input node receives device connection status messages.


## MQTT Communication

The Node-RED flow uses the following MQTT broker configuration:

| Parameter | Value |
|---|---|
| Broker | localhost |
| Port | 1883 |
| Protocol | MQTT 3.1.1 |
| QoS | 0 |
| Keepalive | 60 s |
| TLS | Disabled |

The default configuration assumes that Node-RED and the Mosquitto broker are running on the same computer.


### MQTT Topics

| Topic | Description |
|---|---|
| `de2/pico01/data` | Receives sensor measurements in JSON format. |
| `de2/pico01/status` | Receives device connection status messages. |


### Data Processing

The function node extracts the following values from incoming JSON messages:

| JSON Key | Measurement | Unit |
|---|---|---|
| `t` | Temperature | °C |
| `h` | Relative humidity | % |
| `p` | Atmospheric pressure | hPa |
| `g` | Gas sensor voltage | V |

Each measurement is forwarded to its corresponding gauge and historical chart.

The estimated altitude (`a`) is received from the Raspberry Pi Pico W but is not displayed on the dashboard.

If a measurement is missing from the incoming JSON message, the corresponding output is skipped. This allows the dashboard to continue processing MQ-9 measurements even when BME280 measurements are unavailable.


## Dashboard Layout

The dashboard is divided into three groups.


### Device Status (Stav zařízení)

Displays the current connection status of the Raspberry Pi Pico W.

The device status is represented by:

- 🟢 Online
- 🔴 Offline


### Current Measurements (Aktuální hodnoty)

Displays current sensor measurements using four gauges.

| Measurement | Minimum | Maximum | Unit |
|---|---|---|---|
| Temperature | 0 | 40 | °C |
| Humidity | 0 | 100 | % |
| Atmospheric Pressure | 900 | 1050 | hPa |
| Gas Sensor Voltage | 0 | 5 | V |


### Historical Data (Historie)

Displays four line charts:

- Temperature history
- Relative humidity history
- Atmospheric pressure history
- Gas sensor voltage history

Each chart displays measurements collected over the last hour. Older measurements are automatically removed from the chart.


## Running the Dashboard

### 1. Install Node-RED

Install Node.js and then install Node-RED using npm:

```bash
npm install -g node-red
```

### 2. Configure the Network

Connect the Raspberry Pi Pico W and the computer to the same Wi-Fi network or mobile hotspot.

The Raspberry Pi Pico W requires a 2.4 GHz Wi-Fi network.

Find the IP address of the computer running the MQTT broker:

```bash
hostname -I
```

Set the correct `SSID`, `PSWD`, and `MQTT_BROKER` values in `config.py` and upload the file to the Raspberry Pi Pico W.

### 3. Start the MQTT Broker

Start the Eclipse Mosquitto broker:

```bash
sudo systemctl start mosquitto
```

Verify that the service is running:

```bash
systemctl is-active mosquitto
```

The expected output is `active`.

Make sure the broker is accessible from the Raspberry Pi Pico W on port 1883.

### 4. Start Node-RED

Open a new terminal and run:

```bash
node-red
```

Keep the terminal running and open the Node-RED editor:

http://localhost:1880

### 5. Install Dashboard 2.0

1. Open the Node-RED menu.
2. Select Manage palette.
3. Open the Install tab.
4. Search for `@flowfuse/node-red-dashboard`.
5. Install the package.

### 6. Import the Flow

1. Open the Node-RED menu.
2. Select Import.
3. Import the [flows.json](flows.json) file.
4. Verify the MQTT broker configuration.
5. Click Deploy.

### 7. Start the Sensor Monitor

Run the [main application](../software/main.py) on the Raspberry Pi Pico W.

Wait until the RGB LED turns green, indicating an active Wi-Fi and MQTT connection.

### 8. Open the Dashboard

Open the following address in a web browser:

http://localhost:1880/dashboard/sensor

To access the dashboard from another device on the local network, replace `localhost` with the IP address of the computer running Node-RED.

### 9. Verify MQTT Communication

To monitor incoming MQTT messages, open another terminal and run:

```bash
mosquitto_sub -h localhost -t 'de2/#' -v
```

Sensor measurements and device status messages should appear in the terminal.


## Related Documentation

- [Main Project README](../README.md)
- [Main Application Documentation](../software/README.md)
- [Component Tests Documentation](../software/tests/README.md)
