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