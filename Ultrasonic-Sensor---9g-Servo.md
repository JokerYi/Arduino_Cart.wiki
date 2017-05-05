For further development, the Arduino Cart can add the Ultrasonic Sensor with the Servo to improve the accuracy of obstacle avoidance. 

The HC-SR04 ultrasonic sensor uses sonar to determine distance to an object like bats do. It offers excellent non-contact range detection with high accuracy and stable readings in an easy-to-use package. From 2cm to 400 cm or 1” to 13 feet. It operation is not affected by sunlight or black material like Sharp rangefinders are (although acoustically soft materials like cloth can be difficult to detect). It comes complete with ultrasonic transmitter and receiver module. 
[3](http://randomnerdtutorials.com/complete-guide-for-ultrasonic-sensor-hc-sr04/)
![](http://img.dxcdn.com/productimages/sku_416860_1.jpg)

Servos have integrated gears and a shaft that can be precisely controlled. Standard servos allow the shaft to be positioned at various angles, usually between 0 and 180 degrees. Continuous rotation servos allow the rotation of the shaft to be set to various speeds. The servo in this system is to help the ultrasonic sensor changes three directions and comparing with data with finite state machine.
[4](http://www.instructables.com/id/How-to-usa-a-Servo-motor-Arduino-Tutorial/)
![](https://cdn-learn.adafruit.com/assets/assets/000/002/305/medium800/learn_arduino_motor_servo.jpg?1396781543)



The advantage of adding the ultrasonic sensor and servo is to improve the accuracy of the system to avoid the obstacle. Because the infrared sensor ma not work when it faced metal or plastic; also, if the cart is working outside or other places that have a lot of disturbance of infrared ray, it may not wokrs well. So with the corporation and data communication with the ultrasonic sensor and servo, the Arduino cart and avoid the obstacle better.
However, the disadvantage of adding two sensors together is that the response time will be pretty high. Because it needs to comparing with the three infrared sensor at first, and then the servo need to change three directions and collect data from ultrasonic sensor respectively from three directions. So it means that we spend more time to get a accuracy result. 