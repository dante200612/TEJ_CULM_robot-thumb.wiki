06/06/2023
-----------------
````
#include <Servo.h>

Servo thumb;
int thumbpos;
boolean dir=false;
void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);
  thumb.attach(8);
  thumbpos = 180;
  
}

void loop() {
 
  
 
  if(thumbpos >180){
    thumbpos = 180;
    dir = false;
    delay(500);
  }
  if(thumbpos <0){
    thumbpos = 0;
    dir=true;
    delay(500);
  }
  if(dir==false){
    thumbpos--;
  }

  if(dir==true){
    thumbpos++;
  }
  thumb.write(thumbpos);
  Serial.println(thumbpos);
  delay(15);
  
}

````