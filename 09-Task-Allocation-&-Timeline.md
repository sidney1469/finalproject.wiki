# Gantt Chart
![](https://github.com/sidney1469/finalproject/blob/main/milestone/gantt_chart_a.png)
![](https://github.com/sidney1469/finalproject/blob/main/milestone/gantt_chart_b.png)

# Record of Progress
## 13/05 (Wednesday)

#### Xander
- Researched GPS driver.

#### Fiachra
- Started Raspberry Pi & dump1090 testing.

#### Sidney
- Started dashboard frontend.

## 16/05 (Saturday)

#### Fiachra
- Created ads_b.py - first attempt.

## 18/05 (Monday)

#### Xander
- Created GPS driver - first attempt.
- Wrote BLE peripheral - later deprecated.

#### Fiachra
- Added receive thread to base
- Created initial BLE client thread in base - later deprecated.
- Established working ads_b.py with serial to sensor node and created startup service alongside dump1090.

#### Sidney
- Added frontend
- Established backend->frontend communication.

## 19/05 (Tuesday)

#### Xander
- Added serial functionality to read from pi.

#### Fiachra
- Revised BLE central code and started on dual functionality - later deprecated.

## 20/05 (Wednesday)

#### Xander
- Finished first sensor node revision.
#### Fiachra
- Established first working dual BLE NUS central - later deprecated.

#### Sidney

## 21/05 (Thursday)

#### Xander

#### Fiachra
- Added watchdog timers for each node to handle thread starvation and similar issues.
#### Sidney

## 22/05 (Friday)

#### Xander

#### Fiachra
- Rewrote min-heap functionality for base node. No longer flush the whole heap every time.
- Refactored central BLE code for base node to be used as modular library - moved to lib folder.
- Wrote a BLE handler to hold specific instances for base node.

#### Sidney

## 23/05 (Saturday)

#### Xander

#### Fiachra
- Completely rewrote shell library for base node, to catch up with progression in other base node areas.
- Wrote Kalman Filter and matrix lib for base node.
- Rewrote BlE peripheral for both nodes. Unified, such that the same code can be ran from either node, with options to send and receive. Moved to lib folder.
#### Sidney

## 24/05 (Sunday)

#### Xander

#### Fiachra
- Designed Kalman Filter handler, to keep track of multiple instance for each plane in the heap.
- Designed (lat,lon)->cartesian conversion library to work with library.
#### Sidney

## 25/05 (Monday)

#### Xander
- actuator node to use two 180 degree servos side-by-side.

#### Fiachra
- Created tracker.c to handle the chosen plane, and be called by shell commands sent from dashboard.
- Reworked ads_b.py to correctly reconnect after serial or dump1090 error.
- Made all BLE lib's allow for reconnection.

#### Sidney
- Added calling of shell "plane select" and "plane clear' to choose plane for actuator.

## 26/05 (Tuesday)

#### Xander
- Fixed pi->sensor->base bottlenecking - BLE and Serial.
- Reworked actuator node to use two 180 degree servos side-by-side.
- Tweaked plane sim to more closely simulate dump1090.

#### Fiachra
- Fixed pi->sensor->base bottlenecking - BLE and Serial.
- Added final shell commands.
- Finished and reworked tracking code for chosen plane on Base Node.
- Debugged minheap and added purge functionality.

#### Sidney
- Finished and debugged frontend and backend.
- Finished file system implementation.

## 27/05 (Tuesday)

#### Xander
- Fixed bug with sensor node where gps is never sent if no serial.