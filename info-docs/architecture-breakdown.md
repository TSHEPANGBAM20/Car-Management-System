# Architecture Breakdown

# Application(Web or Mobile)

The application is the user’s interface, and how they will interact with the system, whether it be to instruct it to do a particular function or to receive information from the system.

Responsibilities:

- Display vehicle information
- Display alerts and Notifications
- Facilitate user interaction with system features
- Send user requests to system components

# Embedded layer(Sensors, LED blinkers)

The embedded layer is responsible for getting data from the car, like engine temperature, whether all doors are locked.

Responsibilities:

- Read sensor data like door status,vehicle speed, fuel levels, and driver activity
- Executes physical commands received from system
- Controls outputs. LEDs, buzzers and other indicator

 

# Car Monitoring system

Handles the direct communication between the sensors and the sub systems. It is the bridge.

- Receives sensor data from embedded layer
- Communicates with sub system features
- Receives instructions from sub systems and forwards to embedded layer.

## Car Movement system

The car movement system is focused on the car’s motion and distance, it collects the car’s speed and distance data from the CMS bridge and sends instructions back to the CMS bridge.

Responsibilites:

- Monitors Vehicle speed
- Monitors vehicle distance to car in front and behind, and sides
- Issues warnings where needed
- Sends moivement instructions to cms

## Fuel System

The fuel system, is more about monitoring fuel. It measures the car’s range, and warns the driver when fuel is low.

Responsibilites:

- Monitors fuel levels
- Calculates remaining fuel range
- Tracks fuel thresholds
- Notify driver when fuel is low

## Driver Assistance and Breaking System

The braking system also collects distance and speed data, and uses it to brake the car when a user encounters an emergency to which they cannot necessarily drive..

Responsibilites:

- Monitor driver steering inactivity

- Trigger auto cruise safety procedures
- Lane change requests during emergencu
- Trigger emergency alerts and notifications