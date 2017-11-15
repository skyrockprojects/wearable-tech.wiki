
## 1. [Push button](https://www.arduino.cc/en/tutorial/pushbutton)

#### 4.1 Step 1. Prepare the Arduino and board   
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/step%201.png)    
#### 4.2 Step 2. Place the button    
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/step%202_0.png)     

![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/step%202_1.png) | Button 
----- | ----- 
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/step%202_2.png) | Because the push button’s design works as picture, it's best to place in the middle over the DIP.    

(picture Breadboard from http://ops.ieeebruins.org )    

#### 4.3 Step 3. Link voltage 5V to “+”   
Then the left side column “+” will be 5V. 3.3V is fine, but normally we use 5V.       
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/step%203.png)    
#### 4.4 Step 4. Link ground to “-”    
Then left side column “-” will be grounded.      
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/step%204.png)
#### 4.5 Step 5. Link voltage to push button    
And because of push button’s character so that the whole row 6 is 5V.    
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/step%205.png)
#### 4.6 Step 6. Place **Resistor**    
We need to be aware that there can be variance in electronic signals and “noise” that interfere with and within electronic circuits. This can cause unwanted and even dangerous changes in the electronic signal. To control this we’ll add **resistors** to reduce current flow, divide voltages, and [more](https://l.facebook.com/l.php?u=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DG_i1ZhadTa0&h=ATNmdBe14rulTrVGFpUQTz43hp8MayMDjIKdEHIaELNKZAYXG4tGZ8KSafpCT3CyF0AglcF5N9hwnSLaBHDsfj8RcnbzEQ0WfDXHr8geyXYkUNK37CYge1LFfVeBK8ksB8qOTeW6kBqRWeu13eE3H1KNLjsapiY).    
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/flow_thru_res-complete.gif)    
(gif from http://nolatlabs.com)    
In this case, we place the resistor in order to reduce noise at the push button’s negative pin.     
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/step%206.png)    

#### 4.7 Step 7. Link push button to digital pin2     
To receive current when button pressed.    
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/step%207.png)
#### 4.8 Step 8. Add code     
* [Download](https://www.arduino.cc/en/Main/Software) and install Arduino IDE (Chose one and "JUST DOWNLOAD")    
![](https://github.com/skyrockprojects/summer-program-2017/blob/master/Arduino/Intro/Assets/step%208_1.png)    

(picture from https://www.arduino.cc/ )     

* Copy and Paste the code:     
```processing
int buttonPin = 2;
int LED = 3;

void setup() {
  pinMode(buttonPin, INPUT);
  pinMode(LED, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  if (digitalRead(buttonPin) == LOW) {
    Serial.println("OFF");
    digitalWrite(LED, LOW);
  } 
  else if (digitalRead(buttonPin) == HIGH) {
    Serial.println("ON");
    digitalWrite(LED, HIGH);    
  }
  delay(100);
}    
```         


## 2. [State Change Detection](https://www.arduino.cc/en/Tutorial/StateChangeDetection)
