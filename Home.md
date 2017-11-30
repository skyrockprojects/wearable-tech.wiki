Welcome to the wearable-tech wiki!

### Table of contents
--------
1. Introduction to Lilypad    
2. Product 
3. Challenge and Your Design    


--------
## 1. Introduction to Lilypad    
It's a small and washable Arduino.    
There are different kinds of Lilypad Arduino.    
Like,    
[LilyPad Arduino USB - ATmega32U4 Board](https://www.sparkfun.com/products/12049)    
[LilyPad Arduino 328 Main Board](https://www.sparkfun.com/products/13342)    
[LilyPad Arduino Simple Board](https://www.sparkfun.com/products/10274)    

### 1.1 LilyPad Arduino 328 Main Board
We're going to use LilyPad Arduino 328 Main Board which is common and cheaper one.     
![](https://github.com/skyrockprojects/wearable-tech/blob/master/Asset/Lilypad%20Arduino.png)

But because it doesn't have a usb port, we need a [FTDI](https://www.google.com.tw/search?q=FTDI&safe=active&tbm=isch&tbo=u&source=univ&sa=X&ved=0ahUKEwjOs6LK07PXAhUBUZQKHfOyC1kQsAQIRw&biw=1280&bih=726) to link.    

Here is LilyPad Arduino 328 Main Board pin:    
![](https://github.com/skyrockprojects/wearable-tech/blob/master/Asset/Lilypad%20Arduino_PinOut.jpg)    
   

## 2. Product    
[duduadudua](http://duduadudua.blogspot.tw/2013/06/talleres-de-electro-textiles-y.html)    
[LilyPad Arduino Projects 2007-2010](https://www.youtube.com/watch?v=L4a89n4ZJ5w)    
[Safe&Turn - LilyPad Arduino Proyect](https://www.youtube.com/watch?v=9OpgzLhLjQ0)      
[Go Bionic With These Wearable Arduino Projects](https://www.wired.com/2013/01/wearable-arduinos/)   
...    

## 3. Challenge and Your Design   

### 3.1 Draw your idea and make it into a diagram     
Most difficult thing is wiring. Because conductive wire can connect to each other, it also the reason cause shortcut.    

### 3.2 Put sensors in parallel not in series 
Like a LED need at least 3.3V, so it get less voltage when put in series.

### 3.3 Check all sensors are working frequently
Make sure all the sensors sewing tightly, otherwise it won't work because it don't get power.        

### 3.4 Make sure Lilypad's wires won't block your design

### 3.5 Upload the code 
[How to connect a FTDI to Lilypad](https://github.com/skyrockprojects/wearable-tech/blob/master/Asset/FTDI%20to%20Lilypad.png)    
After connecting to FTDI and opening Arduino IDE.
Coding part is same as the way we taught in Tinkercad or usually way.     
And remember to choose the right port and Board.    
![](https://github.com/skyrockprojects/wearable-tech/blob/master/Asset/Upload%20code%20to%20Lilypad.png)
