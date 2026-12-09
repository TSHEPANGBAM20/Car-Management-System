# The car system vision

With this car system what we want to achieve is to retrieve information from a car, and use it to manipulate the car’s behavior and, get a physical response. The key mission is to get exposed to embedded systems and software engineer's role in the embedded world.



# Microservice Requirements  List (Further break down later prior to feature development)

## 

## Braking system

- If the driver has their hands off the steering wheel for around 90 seconds, the auto cruise system takes over
- If the hands off the driver are off the steering wheel for more than 300 seconds then the car has to  turn on hazard lights, and trun safely into an emergencuy escape lane. from there it triggers the hooter to try to wake you up, and sends an alert to any app user nearby, and emergency services

## Car movement system

- Calculate the distance between client car and car ahead , send a beeper to alert user that they are too close to the car in front of them
- Car lock, for all doors, where the app gives a status of whether your car doors are all locked or unlocked .

## Fuel system

- Record a car’s maximum fuel capacity and establish a halfway point between full and half tank
- Send an alert to the user’s phone via the app,  if their fuel tank is lower(first at 49%, then at 24% fuel capacity or user choice) than the half way of car
- Calculate and display how much range is left over after a litre  of fuel is consumed