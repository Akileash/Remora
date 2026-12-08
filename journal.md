\---

title: "Remora"

github: "https://github.com/Akileash/Remora"

description: "Remora is a small underwater robot that can hear and see. I'm putting two hydrophones on it so it can pick up an underwater pinger and swim toward it on its own, by steering toward whichever side sounds louder. Inside a clear acrylic tube there's going to be a custom ESP32-S3 board I'm routing by hand, plus a depth sensor and an IMU so it can hold its depth and heading. A sleek 3D-printed shell with built-in thrusters goes around all of that. I'm also leaving room to add new sensors and upgrade it later. There is also going to be a camera with \\n\\nI wanted to be a marine biologist growing up because I was obsessed with what lives in the deep sea. I ended up in engineering instead, but that curiosity never left, so now I'd rather build the thing that goes down there. Remora is my first sub that's fully mine from the PCB up, and I want to see how far I can push a cheap one with a sense of hearing."

created\_at: "2026-12-02"

total\_time: "3h"

\---



\# December 7, 2026: First Research. Learned about what an AUV actually needs

<!-- fabricate:entry 5138 -->



\## Where I started



I spent a super long time watching videos on what an AUV is and how people build them. That obviously doesn't count towards my hours, so none of it is included in the time below. Once I understood the big picture (it needs a microcontroller as the brain, motor drivers, depth and orientation sensors, a battery, and a sealed tube). I was initially going to use a PI as the microcontroller, but where is the fun in that? So I ended up wanting to build a custom PCB with an ESP32-S3 because it still has all the computational power I need and also Bluetooth and Wi-Fi capabilities, therefore I can still connect to it and edit the software even after everything has been assembled. I then started looking at the datasheets for those things. An ESP32-S3 also seemed to be a common microcontroller people use for budget projects. 



\## Planning the pin map



In the datasheet, I was mainly planning the pin map for Remora's main board. One module has to drive 3 motor drivers, talk I2C to the depth sensor and IMU, read 2 hydrophone channels, and break out a payload header, so I wanted to know which pins are actually safe before starting the schematic.



!\[](https://fabricate.hackclub-assets.com/fcd30b9d5791e90d7dfdbe3f4049dded76ccfed13ca3b0b2d5e54e5efb09b65d/image-png/image.png)





\## The "R8" costs me three pins ( so i got juked )



The N16R8 has 8 MB of octal PSRAM, which reserves GPIO35, 36 and 37 internally. They look like normal GPIOs in the chip datasheet, but on this module they aren't available, so I don't have many connections as I once thought. Which means, I might have to have separate board for camera and other stuff which is a bit cringe, but oh well.



\## What even is PSRAM?



Basically it's just extra RAM that is outside the chip, and the ESP32-S3 only has about 512 KB built in. I think my control loops and sensor reading should fit easily in that. The 8 MB only matters for big buffers like camera additions. So I don't need it for v1, since I'm planning on having everything to be modular/expandable so that I can add a camera in the future if I need to.



\## Strapping pins



GPIO0, 3, 45 and 46 set boot behavior at reset, so I'm keeping motor driver and sensor lines off them. A pin pulled the wrong way at power-up can make the board boot into the wrong mode.



!\[](https://fabricate.hackclub-assets.com/2d535a78f61f4aa733b858c4a27b96ace1a09e2cd1fe00d8e2c0725fd3a546ab/image-png/image.png)



\## How Remora will "hear"



A hydrophone (an underwater microphone) gives voltage that changes over time, and an ADC turns those voltages into numbers. Since the Wifi uses ADC2, I want to try to keep both hydrophones on ADC1



To spot a pinger's pitch I need evenly spaced readings, so I plan to use continuous mode, where the chip reads at a fixed speed and gives me a batch. Comparing left and right loudness tells Remora which way to steer. I still need to measure my buzzer's pitch to choose the reading speed. Not exactly how ill measure if something is below or above, but it's a work in progress. 



\## How I'll flash it



I'll flash over USB-C the first time and then have the plug in method incase something ever goes wrong. However the plan is to have it be able to update over Wi-Fi on land. Wi-Fi doesn't work through water, so updates can only happen out of the water or when Remora surfaces. I'm thinking about making it having the option of being either tethered or autonomous, but I'm not fully sure though yet.



\## Next



Pick how the camera connects, then research the possible motor drivers.



\*\*Total time spent: 3h\*\*



