![Software stack for the system](https://raw.githubusercontent.com/ese-519/Sanguis-G10/master/img/sw2.png)
## LCD driving
The LCD we choose to use is the ILI9341, which is common and cheap. Compared to the 12864 LCD we used in previous Lab, this LCD is much more complex in several aspects: larger data which needs to be transferred, since this is 320x240 plus 2 byte color depth (RGB565); non-standard SPI interface, which needs to toggle Data/Command line for each communication; more configuring registers, as we need to specify contrast, brightness, driving voltage, sequential communication parameter, gamma correction and more to make it work. There are numerous libraries on the Internet, but they are mostly based on Arduino, which is heavy and based on bit-banging.

This is not suitable for our application, as updating one frame to LCD will take up almost 1/2 second. And with bit-banging we will not be able to do anything else at the same time, which is not good for background tasks like wifi and Bluetooth. So we wrote a library from scratch to use hardware SPI and DMA to complete the data transfer. And we can then use interrupt with mutex semaphore to switch content back to rendering task. The DMA buffer has max length of 4094 bytes, so we used a DMA describer chain to hook up a series of DMA buffer to send entire frame. The toggling of D/C line is done by pre-transfer interrupt of SPI.

## Camera driving
We choose to use OV7670 as it is cheap and functional enough for our use. As the esp32 does not have dedicated driver for camera, we have to use some other solution to do the camera capturing. The OV7670 library for esp32 on the Internet is based on the version with FIFO buffer, which does not have frequency requirement for the device. But it is much more expensive and cost about 3 times than non-FIFO version.

The difficulty for capturing with non-FIFO version is the camera has lowest frequency requirement of around 10MHz, and we are not able to read a byte from GPIO directly from ESP32 with given API in a single cycle, so we have to use something else to do the reading. There is a I2S peripheral on the esp32, which can be used to capture 16 bits data with external clock, so we can use this module to help.

To be able to capture image and get photos with proper adjustment, we initialize the camera by setting several registers via SCCB bus. The bus is similar to I2C bus, so we use the given I2C API with some customization to do the job. The chip needs external clock signal to work, which need around 16MHz. We use the LED control module of ESP32 to provide the functionality.

## Camera capturing
The capturing of image from the camera is done by the cooperation of several interrupts, tasks and semaphores. The process starts by enabling GPIO interrupt for VREF signal, which indicates the beginning of a frame. 
Then the I2S peripheral will starting sampling on D0-D7 data lines with reference to PCLK signal, which indicates each pixel. The captured data will be sent to a ring buffer with length of 4 lines which is in limited 8 bits addressable zone in the memory to enable faster byte level operation.

The GPIO interrupt will also handle the HREF signal, which indicates the end of line and send the address for the line data to compress task (remove 8 redundant zeros in the 16-bit data) via a queue, and save it to a larger RAM area for LCD buffer.

When all lines of a frame is done, the compress task will release the CPU as it will hang up when the queue is empty, and send a semaphore to CPU0 to start pushing LCD buffer onto LCD screen via SPI and start image filtering task.
![](https://raw.githubusercontent.com/ese-519/Sanguis-G10/master/img/sw1.png)

## Wireless functionality
We did try separate tasks for pushing data onto cloud via MQTT protocol over lwip stack and TLS encryption, and sending data to mobile phone via a custom GATT with BLE when in power saving mode. However, when haven't got enough time to reschedule the entire task sets to make system work without conflicting and write a Android client to display the transferred data properly.