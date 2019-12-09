#include <Servo.h>
Servo downservo;
Servo upservo;
char t;
 
void setup() {
pinMode(6,OUTPUT);   //left motors forward
pinMode(7,OUTPUT);   //left motors reverse
pinMode(8,OUTPUT);   //right motors forward
pinMode(9,OUTPUT);   //right motors reverse
upservo.attach(4);
downservo.attach(2);

Serial.begin(9600);
 
}
 
void loop() {
if(Serial.available())
{
  t = Serial.read();
}
 
if(t == '1'){            //move forward(all motors rotate in forward direction)
   digitalWrite(6,HIGH);
  digitalWrite(7,LOW);
  digitalWrite(8,LOW);
  digitalWrite(9,HIGH);
}
 
else if(t == '2'){      //move reverse (all motors rotate in reverse direction)
  digitalWrite(6,LOW);
  digitalWrite(7,HIGH);
  digitalWrite(8,HIGH);
  digitalWrite(9,LOW);
}
 
else if(t == '4'){      //turn right (left side motors rotate in forward direction, right side motors doesn't rotate)
    digitalWrite(6,LOW);
  digitalWrite(7,HIGH);
  digitalWrite(8,HIGH);
  digitalWrite(9,HIGH);
}
 
else if(t == '5'){      //turn left (right side motors rotate in forward direction, left side motors doesn't rotate)
    digitalWrite(6,HIGH);
  digitalWrite(7,LOW);
  digitalWrite(8,HIGH);
  digitalWrite(9,HIGH);
}


 
else if(t == '3'){      //STOP (all motors stop),,2
  digitalWrite(6,HIGH);
  digitalWrite(7,HIGH);
  digitalWrite(8,HIGH);
  digitalWrite(9,HIGH);
}

else if(t == '6'){            //move forward(all motors rotate in forward direction)
 
  downservo.write(100);
  upservo.write(20);
  delay(1000);
  downservo.write(150);
  upservo.write(20);
  delay(1000);
  downservo.write(150);
  upservo.write(0);
  delay(1000);
  downservo.write(100);
  upservo.write(0);
  delay(10000);  
}
 
else if(t == '7'){      //move reverse (all motors rotate in reverse direction)
  downservo.write(100);
  upservo.write(0);
  delay(1000);
  downservo.write(150);
  upservo.write(0);
  delay(1000);
  downservo.write(150);
  upservo.write(20);
  delay(1000);
  downservo.write(100);
  upservo.write(20);
  delay(10000);
}
delay(100);
}