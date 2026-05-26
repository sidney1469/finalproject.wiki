# 1. Dashboard Data Vision

The web dashboard should be able to plot aircraft and user (Base Node) position, with no loss of data as received from the base. It should be able to plot at least 30 planes at once, and store 60 seconds of plane data for each plane.

# 2. Dashboard to Actuator Communication

User should be able to select and toggle to a plane on the dashboard and have the servo reflect the planes position within a 3 second window.

# 3. Actuator Accuracy

The servo be able to update position to point at the chosen plane no less then once per second, to within 15 degrees of precision.

# 4. Min-Heap

The Base Node should store data for 30 planes as received from the Sensor Node in a min-heap.

# 5. System runtime & Memory Management

Memory will be dynamically managed across the 3 nodes, such that the system can run for at least 10 minutes with no issues.

# 6: Maintain Good Code Style and Coding Practices

Code will reflect the Google C++ Style Guide and code will be sufficiently commented.