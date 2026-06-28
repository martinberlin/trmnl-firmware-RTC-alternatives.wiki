The explanation on how to flash this firmware is written directly in this trmnl.com article

https://help.trmnl.com/en/articles/10271569-manually-flash-firmware

### One error, 3 solutions

On the TRMNL 5.2 device given as present to Skygate I committed an error:

The device is flashed with the original TRMNL Firmware instead of using this modified fork.

### What's the problem?

The only problem is that the hardware of the 5.2 device has a special setup where the device goes fully OFF instead of staying in "deepsleep". That means that using the standard TRMNL Firmware it will never wake up since it uses deepsleep with a given time. That time is internally counted using a mini chip called ULP (Ultra low consumption Processor) that in case of using the hardware of Sensoria S3 will not count anything, since is powered off:

https://github.com/user-attachments/files/29427884/schematics_v7_raw_1.2.pdf

## 1st solution and the easiest one

To leave the device connected to USB-C. That forces the system to never fully switch OFF. But obviously means a cable is always present which can be a bit invasive 


## 2nd solution involves flashing this fork

Just clone this into a local folder and install Platformio IDE (VSCode with a plugin). 
Lastly just follow TRMNL article to flash it. This fork has a modified code that wakes up using the RV3032 RTC after some time, sadly not always matching TRMNL standards but it does wake up, and battery lasts quite a long time much longer, than OWN trml devices!

IMPORTANT: Branch with this update is [trmnl_x](https://github.com/martinberlin/trmnl-firmware-RTC-alternatives/tree/trmnl_x) 

## 3rd and last solution is to solder a Resistor and involves a soldering iron

Not recommended but is one that can literally convert this into a standard TRMNL device.
It's basically adding a 10K or similar value resistor between IO21, that is power hold pin, and 3V3. (Anything from 2K to 15K will work)
A pull-up resistor to skip the full complete power-off mechanism. I can provide images if anyone wants to go for this but would prefer option 2!