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