## 13/05 (Wednesday)

#### Xander
- Researched GPS driver

#### Fiachra
- Started Raspberry Pi & dump1090 testing

#### Sidney
- Started dashboard frontend

## 16/05 (Saturday)

#### Fiachra
- Created ads_b.py - first attempt

## 18/05 (Monday)

#### Xander
- Created GPS driver - first attempt
- Wrote BLE peripheral - later deprecated

#### Fiachra
- Added receive thread to base
- Created initial BLE client thread in base - later deprecated
- Established working ads_b.py and service alongside dump1090

#### Sidney
- Added frontend
- Established backend->frontend communication

## 19/05 (Tuesday)

#### Xander
- Added serial functionality to read from pi

#### Fiachra
- Revised BLE central code and started on dual functionality - later deprecated

## 20/05 (Wednesday)

#### Xander
- Finished first sensor node revision
#### Fiachra
- Established first working dual BLE NUS central - later deprecated

#### Sidney

## 21/05 (Thursday)

#### Xander

#### Fiachra

#### Sidney

## 22/05 (Friday)

#### Xander

#### Fiachra

#### Sidney

## 23/05 (Saturday)

#### Xander

#### Fiachra

#### Sidney

## 24/05 (Sunday)

#### Xander

#### Fiachra

#### Sidney

## 25/05 (Monday)

#### Xander
- actuator node to use two 180 degree servos side-by-side

#### Fiachra
- Reworked ads_b.py to correctly reconnect after serial or dump1090 error.

#### Sidney

## 26/05 (Tuesday)

#### Xander
- Fixed pi->sensor->base bottlenecking - BLE and Serial
- Reworked actuator node to use two 180 degree servos side-by-side
- Tweaked plane sim to more closely simulate dump1090

#### Fiachra
- Fixed pi->sensor->base bottlenecking - BLE and Serial
- Added final shell commands
- Finished and reworked tracking code for chosen plane on Base Node
- Debugged minheap and added purge functionality

#### Sidney
- Finished and debugged frontend and backend
- Finished file system implementation