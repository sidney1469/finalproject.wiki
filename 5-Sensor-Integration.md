# RTL2832U

The RTL23832U has encoded data packets streamed over serial through a USB port, this data will be extracted using Dump1090 which is a prebuilt software package. Dump1090 has a lot of inbuilt capabilities, however the functionality of interest is that it can post the data to a locally hosted website (http://<host>:8080/data/aircraft.json). This will make it easy to scrape json formatted plane data from the website using a python file calling http GET requests on the same port.

# SAM-M8Q

The SAM-M8Q will be connected via serial (RX and TX) pins, the serial output from the SAM-M8Q is straight forward. The format for which is specified in the wireless network communications section below. A simple UART based driver will register callback functions on the UART receive line and store each line of gps data into a buffer on the Sensor Node.