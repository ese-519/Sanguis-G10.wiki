## Routing
We change several times for the circuit design. 
1.We first built up a fundamental circuit with ESP32 connected to Camera and LCD Touchscreen. However, when we trying to connect the RTC, DS1302, we found that we already run out of all the useable pins on ESP32. It was a very serious problem because we still needed lots of pins for LED, switch and motor. 
2.As a result, we make some changes. We changed DS1302 to PCF8523 because PCF8523 uses I2C which can share pins with LCD’s I2C pins. Also, we decided to use 74HC166 which is a parallel-in/serial-out shift register and can help us save 7 pins. However, when we tested the circuit, we found that the camera we use requires at least 10MHz which 74HC166 cannot follow. 
3.We changed the design again and use two transparent latches, 74HC573, to handle the problem of lacking pins. And still for saving pins, we apply an inverter, 7404, so that we can use one pin of ESP32 to control the LE and OE of the latches at the same time. Finally, we solve the problem of lacking pins. 
![](https://raw.githubusercontent.com/ese-519/Sanguis-G10/master/img/sch1.png)
![](https://raw.githubusercontent.com/ese-519/Sanguis-G10/master/img/sch2.jpg)

## Pump Design
We use a stepper motor, a syringe and a tube to design and build up a cheap and functional pump. 
At first, the idea of the Penn medicine students about the pump was a blowing-air centrifugal pump. Then they changed their chip’s design to fit a sucking-air volumetric pump. 
Because the pump they use to test is a very expensive manual-controlled one, we decided to design our own pump by much more cheaper components whose volume, at the same time, can be controlled by our microcontroller. 
We chose a syringe and a tube with suitable size. And find a very cheap stepper motor (2.5V). Then after several times of trying, we came up with a way to fix the body of syringe and the motor on a paddle that cannot move and fix the end of syringe on the screw rod nut. We also design and build the complicated structure for the pump. 
Later, we came up with a design to fix on the switch on the board, so whenever the pump is going to reset, the stepper motor will not stop until it hits the switch, which bring a feedback to the microcontroller. 
![](https://raw.githubusercontent.com/ese-519/Sanguis-G10/master/img/pump1.jpg)

## Case Design
We design an unbreakable and nice structure by laser-cutting acrylic to hold the whole system and case it by laser-cutting MDF. 
In the very beginning, we just held the camera and chip to test with rough stand and covered the structure with a box. 
In order to fix all the components of the system one thing for all, we learned SolidWorks from zero and finally design a structure by laser-cutting acrylic. 
The structure is fixed by lots of small part combined together and is mainly divided into several layers. The bottom layer is for pump made by syringe and stepper motor, which also have some structure to fix them on the bottom. The second layer is for the circuit. The third layer is just for camera. The forth layer is for chip to test. And there also a stand above it to hold the end of the tube which can perfectly fit into the chip. 
![](https://raw.githubusercontent.com/ese-519/Sanguis-G10/master/img/case1.png)
![](https://raw.githubusercontent.com/ese-519/Sanguis-G10/master/img/case2.png)
![](https://raw.githubusercontent.com/ese-519/Sanguis-G10/master/img/case3.jpg)
![](https://raw.githubusercontent.com/ese-519/Sanguis-G10/master/img/case4.jpg)