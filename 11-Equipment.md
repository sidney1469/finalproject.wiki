Core Sensing & Tracking Hardware  
- RTL2832U SDR — Software‑defined radio used to receive 1090 MHz ADS‑B broadcasts from aircraft.  
- SAM‑M8Q GPS Receiver — Provides real‑time geolocation for the user to compute bearing to selected aircraft and show location on dashboard  
  
Embedded Nodes (Zephyr / BLE)  
- Xiao BLE Sense (nRF52840) ×3  
  
- Node 1: Receives parsed ADS‑B packets from PC and transmits compressed telemetry over BLE  
- Node 2: Forwards aircraft data to dashboard PC and relays commands to actuator node  
- Node 3: Controls servo and reads GPS to compute pointing direction  
  
Actuation Hardware  
- Servo Assembly — Mechanism that physically rotates to point toward the selected aircraft.  
  
Processing & Dashboard Systems  
- Raspberry Pi 3B+ — Runs dump1090 to decode ADS‑B messages from the RTL‑SDR.  
- PC: Hosts the web dashboard for map visualisation and aircraft selection  
 
Supporting Components  
Male–Male Jumper Wires — For prototyping and inter‑board connections.  
  
USB‑A to USB‑C Cables