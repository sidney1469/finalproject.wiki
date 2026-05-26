# Xander

## Sensors + Data Handling (Sensor Node)

Xander focussed on embedded code for the Sensor Node, which included a zephyr driver for the gps module. This required establishing a BLE peripheral connection with the Base Node, and formation of data packets containing both plane and gps telemetry. The Raspberry Pi was set up as a sensor controller for the RTL2832U, piping incoming data to the node over UART serial. Data is decoded, filtered, sorted and packaged to .json. A zephyr driver was created for the SAM-M8Q GPS module, and gps data is sent to the Base Node when required. The Node handles package BLE timing, alongside sensor polling for both sensors.

# Fiachra

## Core Intelligence + Control (Base Node)

Fiachra focussed on writing embedded code for the Base Node, as well as python code for the Raspberry Pi sensor controller. For the Base Node, two BLE NUS central connections were established to work with peripheral connections at the Actuator Node, and Sensor Node respectively. The Base Node parses incoming .json data, and formats it as a min-heap. The Base Node also runs a Kalman Filter on the incoming data. It also continuously tracks positional data for a chosen plane (dashboard), and relays that information to the sensor node for actuator tracking. Fiachra also developed a UART serial communication with the dashboard, with ability to send data to, and receive data/requests from the dashboard. Finally, the chosen plane (dashboard) position is communicated to the Actuator Node. The Base Node also maintains a multi-threaded state machine and manage memory throughout.

# Sidney

## Dashboard + Actuation + Integration

Sidney handled dashboard design, and integration as well as embedded code for the Actuator Node. This involves creating a Zephyr driver for the 2-axis servo at the Actuator Node, utilising PWM. Sidney introduced a BLE NUS peripheral connection to receive positional commands from the Base Node. He also developed the web dashboard UI to display current planes and plane data and allow for user selection of visible planes. It is also able to visualise the continuous flight path of the chosen plane, and send the selected plane ID to the Base Node.
