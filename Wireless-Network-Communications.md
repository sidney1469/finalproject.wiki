## Wireless Network Communications

### Raspberry Pi

The Raspberry Pi is responsible for receiving the information from the RTL2832U transponder using Dump1090, once processed, the relevant plane information will be sent via serial in a json format to the zephyr based Sensor Node. The json format will be the following.

    {
    "plane_count": int,
    "planes": [
        {
        "hex": str,
        "lat": float,
        "long": float,
        "head": float,
        "velo": float
        },
        ...
    ]}

### Sensor Node

The Sensor Node is responsible for the following:

- Reading GPS data from the SAM-M8Q (via UART pins)
- Receiving plane data from the Raspberry Pi (via USB-C) // Also power
- Sending new json packet with both sets of data

The SAM-M8Q continuously sends GPS data over UART in the form

    $GNGGA,UTC,LATITUDE,N,LONGITUDE,E,QUALITY,SATELLITE_COUNT,HDOP,ALTITUDE,M,CHECKSUM

a polling function will read the current value and package the data with the plane data from the Raspberry Pi.

The packaged packet will be transmitted via BLE to the Base Node, this will use BLE NUS to communicate with the other zephyr based xiao board. The packet will be formatted in json with the following format.

    { "plane_count": int,
    "planes": [
    {"hex": str, "lat": float,
    "long": float, "head": float,
    "velo": float},
    ...
    ], "position": [
    {"lat": float, "long",
    float, "alt": float }]}

### Base Node

The Base Node is responsible for the following:

- Receiving telemetry data from Sensor Node
- Filtering for closest planes and passing data to the PC for display on the web dashboard
- Calculating the required servo positions and communicating to the Actuator Node

The communication to the Actuator Node will be via BLE NUS communication where it will send json encoded pitch and yaw values.

    {"pitch": float, "yaw": float}

### Actuator Node

The Actuator Node receives the required pitch and yaw values from the Base Node and moves the servos using PWM signals connected to GPIO pins.

### Message Protocol Diagram

![](https://github.com/sidney1469/finalproject/blob/main/milestone/message_protocol_diagram.png)

### Interface Diagram

![](https://github.com/sidney1469/finalproject/blob/main/milestone/interface_diagram.png)
