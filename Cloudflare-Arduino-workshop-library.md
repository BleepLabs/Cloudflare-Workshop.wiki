[This](https://github.com/BleepLabs/Cloudflare-Workshop/blob/main/Code/cloudflare_arduino_workshop_library/cloudflare_arduino_workshop.h) library [(ZIP file)](https://downgit.github.io/#/home?url=https://github.com/BleepLabs/Cloudflare-Workshop/tree/main/Code/cloudflare_arduino_workshop_library)  puts all the extra functions we'll need for the workshops in one place.  
The only other library you need to install is [WS2812 serial](https://github.com/PaulStoffregen/WS2812Serial) ([zip file](https://github.com/PaulStoffregen/WS2812Serial/archive/refs/heads/master.zip)).  
    
### LED functions:    
`ledGrid.begin()' must be done in `setup()` to start the LED library.   
    
`set_pixel_HSV(led to change, hue,saturation,value aka brightness)`
LEL to change is 0-63. All other are 0.0 to 1.0. If you give a value over 1.0 it will wrap around.   
Hue - 0 is red, then through the ROYGBIV to 1.0 as red again.  
Saturation - 0 is fully white, 1 is ful color.  
Value - 0 is off, 1 is the value set by max_brightness. It's not called brightness since, unlike in photoshop, we're going from black to fully lit up.   
  
`#define max_brightness X` Optional. Default is 0.1. Setes the max brightness level. 1.0 is crazy bright. Set this in the initilization secdion after `#include <cloudflare_workshop.h>` 
  
`ledGrid.show()` Send the data loaded with `set_pixel_HSV` to the LED array. Sould only be done at a desired "frame rate", not just in the bottom of the loop as fast as possible.  
  
### Digital Smooth:
A class for smoothing analog readings.  
Create instaces with `digitalSmoothing sm1;`. sm1 is can be any name.  
Smooth readings with: 
`raw1 = analogRead(A0);`  
`smoothedPot1 = sm1.smooth(raw1);`  

### fscale:  
fscale is an a more featureful version of [map](https://www.arduino.cc/reference/en/language/functions/math/map/) that can apply a exponential or logarithmic curve to the output.    
`fscale( inputValue, originalMin, originalMax, newBegin, newEnd, curve)`  
All inputs are floats. Shape is -1.0 for exponential, 0 for linear, 1.0 for log   
    
   
[Here's an example](https://github.com/BleepLabs/Cloudflare-Workshop/blob/main/Code/cloudflare_ardunio_library_example/cloudflare_ardunio_library_example.ino) incorporating all of these functions.  
   


 