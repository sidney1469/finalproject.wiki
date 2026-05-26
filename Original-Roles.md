### Xander

#### Sensors + Data Handling (Sensor Node)

Xander will focus on embedded code for the Sensor Node, as well as python code for the Raspberry Pi sensor controller. This will require establishing a BLE peripheral connection with the Base Node, and formation of data packets containing both plane and gps telemetry. The Raspberry Pi will be set up as a sensor controller for the RTL2832U, piping incoming data to the node over UART serial. Data will be decoded, filtered, sorted and packaged to .json. A zephyr driver for the gps module will be utilised, and gps data will be sent to the Base Node when required. The Node will have to handle package BLE timing, alongside sensor polling for both sensors.

### Fiachra

#### Core Intelligence + Control (Base Node)

Fiachra will focus on writing embedded code for the Base Node, as well as an initial zephyr driver for the gps module. Firstly, a zephyr driver will be created for the SAM-M8Q GPS module. Then for the Base Node, two BLE NUS central connections will be established to work with peripheral connections at the Actuator Node, and Sensor Node respectively. The Base Node must also parse incoming .json data, and format it as a min-heap. The Base Node will have to run a Kalman Filter on the incoming data, and compute nearest calculations such as relative position. It should also be able to continuously track positional data for a chosen plane (dashboard). Fiachra will also develop a UART serial communication with the dashboard, with ability to send data to, and receive data/requests from the dashboard. Finally, the chosen plane (dashboard) position should be communicated to the Actuator Node. The Base Node must also maintain a multi-threaded state machine and manage memory throughout.

### Sidney

#### Dashboard + Actuation + Integration

Sidney will handle dashboard design, and integration as well as embedded code for the Actuator Node. This will involve creating a Zephyr driver for the 2-axis servo at the Actuator Node, utilising PWM. Sidney will introduce a BLE NUS peripheral connection to receive positional commands from the Base Node. He will also have to develop the web dashboard UI to display current planes and plane data and allow for user selection of visible planes. It should also be able to visualise the continuous flight path of the chosen plane, and send the selected plane ID to the Base Node.
