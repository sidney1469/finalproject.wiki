## Algorithms

### Base Node

- Min-heap - For storing 30 closest planes and details
- Kalman Filter - For smoothing out location data

### Web Interface

- Uber's H3 algorithm - Heat mapping on the interface for mapping hot spots for planes

## DIKW Pyramid Abstraction

![](https://github.com/sidney1469/finalproject/blob/main/milestone/DIKW_diagram.png)

## Project Software/Hardware management

![](https://github.com/sidney1469/finalproject/blob/main/milestone/gantt_chart_a.png)
![](https://github.com/sidney1469/finalproject/blob/main/milestone/gantt_chart_b.png)

## Zephyr RTOS Advanced Libraries and Kernel Features

| Library | Description | Nodes Utilised |
| ----------- | ----------- | ----------- |
| `<zephyr/sys/min_heap.h>` | For storing closest 30 plane data. | Base Node |
| `<zephyr/bluetooth/services/nus.h>` | For communication between nodes. | All Nodes |
| `<zephyr/bluetooth/bluetooth.h>` | To support communications between nodes. | All Nodes |
| `<zephyr/drivers/pwm.h>` | To drive the servo motor. | Actuator Node |
| `<zephyr/sys/json.h>` | For communicating via serial between nodes. | Base Node and Sensor Node |
| `<zephyr/shell/shell.h>` | To help with communication between nodes and driving shell commands. | Base Node |
| `<zephyr/drivers/uart.h>` | For driving communication between the Sensor Node and SAM-M8Q GPS. | Sensor Node |
| `k_thread` | For handling multithreading and state machines in each node| All nodes |
| `k_work` | For offloading high intensity tasks such as Kalman, or heap handling| Base Node |
# Equipment

- RTL2832U - Radio transponder
- SAM-M8Q - GPS Receiver
- Xiao BLE Sense board \* 3
- Pan & Tilt Servo
- Raspberry Pi 3B+
- Laptop/PC
- Assorted male/male wires
- Assorted USB - USB-C cables