### Here’s how to get everything up and running so you can upload code to your Teensy:

1. Download and install the[ Arduino IDE](https://www.arduino.cc/en/Main/Software) (not the web editor) and[ teensyduino](https://www.pjrc.com/teensy/td_download.html). 
Don’t use the win 10 app store version, just download the installer.  
For OSX use "[OS software](https://www.pjrc.com/teensy/td_153/Teensyduino_MacOS_Catalina.zip)" and allow it to access your documents folder as described [here](https://www.pjrc.com/teensy/td_download.html#mac_documents_folder). 
1. Install the Arduino IDE first, then Teensyduino.
1. If you're on PC open "Arduino". If you're on mac open "Teensyduino".   In the tools menu. Under Board select “Teensy 3.2” Under port select whichever one says “Teensy 3.2” under “Teensy ports”. The port number on yours will be different and will change based on the USB port you're using. It will show also up differently on different systems. Once it opens up close the program then open it back up. 
1. Download [this](https://github.com/PaulStoffregen/WS2812Serial/archive/refs/heads/master.zip) and [this](https://downgit.github.io/#/home?url=https://github.com/BleepLabs/Cloudflare-Workshop/tree/main/Code/cloudflare_arduino_workshop_library) library. Install them by going to "Sketch > Include Library > Install . ZIP library" for each. 
1. Download [this](https://downgit.github.io/#/home?url=https://github.com/BleepLabs/Cloudflare-Workshop/tree/main/Code/test1) code and open it.  
1. Plug the teensy up to your computer with a micro USB cable. The device has a tiny orange LED on the side opposite the USB jack that will blink when you plug it in. Your computer might also install some things which is fine.   
![](https://raw.githubusercontent.com/BleepLabs/Cloudflare-Workshop/main/Docs/USB-in-teensy.jpg)    
1. Upload the code by going to "Sketch > Upload"  
The Arduino IDE will do some work then the Teensyduino window will pop up. It should automatically upload the code. If Arduino or the Teensyduino window says this didn’t happen, press the small white button on the Teensy.    
![Teensyduino window](https://github.com/BleepLabs/Dadageek-August20/blob/master/images/teensyduino%20window.jpg?raw=true)   
Once uploaded the light will blink differently from before. You can change the two variables at the top of the code to alter the blinking.    
  
***

One of the most common issues that occurs after everything is installed is that the Teensy isn't showing up in the port list. There a few things to try if this happens:   
* Try a different USB port  
* Use it without a hub if possible. USB C hubs on new macs seem to have this issue a lot. Try moving the hub to a new port.  
* Try a new USB cable, even if you're sure that it's good. I've had people tell me a cable works on one device but not another.    
   
Feel free to email me about any issues. drbleep@bleeplabs.com.   
