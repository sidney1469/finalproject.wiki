The system is made up of three zephyr nodes,a Raspberry Pi node, and a PC

- **PC**:  The PC will manage the data incoming from the base node and utilise a backend and frontend for the web interface. The Backend will be scripted in Python and HTTP requests will be handled via FastAPI to the frontend. The frontend will be implemented using the React javascript framework to keep the inteface sleek and user friendly the HTTP requests will be handled using Axios.
- **Raspberry Pi**: A lightweight data scraper that will take information from the RTL2832U and pass it on to the Sensor Node, a Raspberry pi was selected as it is able to run Dump1090
- **Sensor Node**: Receives the sensor data from the SAM-M8Q and the transmitted sensor data from a Raspberry Pi connected to the RTL2832U
- **Base Node**: This node will perform most of the computation and acts as a relay from the Sensor Node to the web interface on the PC. The Base Node will also send commands to the servo motors through the Actuator Node
- **Actuator Node**: This node will have a PWM actuator driver installed and will operate the pan & tilt servos based on position commands from the Base Node


# Hardware Architecture - Block Diagram

![](https://github.com/sidney1469/finalproject/blob/main/milestone/block_diagram.png)

# Software Architecture - Flow Charts
## Base Node Threads
![](https://github.com/sidney1469/finalproject/blob/main/milestone/base_threads_a.png)
![](https://github.com/sidney1469/finalproject/blob/main/milestone/base_threads_b.png)
## Actuator Node Threads
![](https://github.com/sidney1469/finalproject/blob/main/milestone/actuator_threads.png)
## Sensor Node Threads
![](https://github.com/sidney1469/finalproject/blob/main/milestone/sensor_flowchart.png)