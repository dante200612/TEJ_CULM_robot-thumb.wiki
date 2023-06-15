05/30/2023
---------------------------

````
#include <Servo.h>

Servo thumb;
int thumbpos, buttonone=6, buttontwo=7;
boolean buttononestate, buttontwostate;
void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);
  thumb.attach(8);
  pinMode(buttonone, INPUT);
  pinMode(buttontwo, INPUT);
}

void loop() {
  // put your main code here, to run repeatedly:
  buttononestate = digitalRead(buttonone);
  buttontwostate =digitalRead(buttontwo);

  if(buttononestate == HIGH){
    thumbpos++;
  }
  
  if(buttontwostate==HIGH){
    thumbpos--;
  }
  
 
  if(thumbpos >180){
    thumbpos = 180;
  }
  if(thumbpos <0){
    thumbpos = 0;
  }
  thumb.write(thumbpos);
  Serial.println(thumbpos);
  delay(50);
  
}
````



06/15/2023
----------------------
````
//including the servo library
#include <Servo.h>

// These constants dont change
const int analogInPin = A0;  
const int analogOutPin = 9; 

//creating the servo "thumb"
Servo thumb;
//creating variables that will change
int sensorValue = 0, outputValue = 0, thumbpos;    

//code that runs once at the beggining
void setup() {
  Serial.begin(9600);
  //attaching the servo to digital pin 8
  thumb.attach(8);
  //setting the thumb position to 180
  thumbpos =180;
  //setting the position of the servo to the thumbpos variable
  thumb.write(thumbpos);
} //void setup() ends

void loop() {
  // read the analog in value:
  sensorValue = analogRead(analogInPin);
  // map it to the range of the analog out:
  outputValue = map(sensorValue, 0, 1023, 0, 255);
  // change the analog out value:
  analogWrite(analogOutPin, outputValue);
  
  //running the thumbControl function and setting the thumb position to the return value
  thumbpos = thumbControl(sensorValue);
  thumb.write(thumbpos);
  
  // print the results to the Serial Monitor:
  Serial.print("sensor = ");
  Serial.print(sensorValue);
  Serial.print("\t output = ");
  Serial.println(outputValue);

  // wait 2 milliseconds before the next loop 
  delay(2);
}



//creating the function that controls the servo
int thumbControl(int sensorValue){
  int pos;
  
  //creating an if statement that checks if the value of the muscle sensor is above 150(muscle contracted) which lowers the thumb
  // or if its below 150(muscle extended) which raises the thumb
  if(sensorValue >150){
    pos--;
  }

  else{
    pos++;
  }

  //creating an if statment that makes the max of the thumbposition 180 and min 0
  if(pos > 180){
    pos = 180;
  }

  else if(pos<0){
    pos =0;
  }
  
  return pos;
}// thumbControl() ends
````