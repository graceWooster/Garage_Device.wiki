# Prototype
The device is composed of several components: the esp-32, which does all the processing, the sensor, which sends and receives ultrasonic sensors for distance calculation, the led which lights up differently to notify the user of different things, and the button, which allows the user to toggle different settings.

For my first prototype, I just had the sensor and the esp-32. We displayed the distances recorded over the serial monitor in the Arduino IDE.

Later on, I added a led that changes colors when it detects an object at different distances. Then, I added a button to allow the user to set a distance, and change units of measurement. The led would also flash when setting the distance. For ease of testing, I added an OLED display that displayed the distance followed by the unit.
# Testing
I tested 3 different ultrasonic sensors: HC-SR04, US-100, and the AJ-SR04M. We wanted them to be accurate and reliable. We tested them one-by-one and simultaneously to see how accurately they detected distances. They were running on a simple program that calculated the distance by how long it took for the signal to bounce back to the sensor.
