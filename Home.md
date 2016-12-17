int SpeedL = 40;
int SpeedR = 40;
int s1, s2;
int sum;
void setup() { 
} 
void loop() 
{ 
forward(); 
left(); 
forward(); 
right();
forward();
revers(); 
} 
void sensor() 
{ 
s1 = digitalRead(A1);
s2 = digitalRead(A2);
} 
void stp()
{ 
analogWrite(5, 0);
analogWrite(6, 0);
delay(1000);
} 
void left()
{ 
sensor();
digitalWrite(4, HIGH);
analogWrite(5, 40);
digitalWrite(7, HIGH);
analogWrite(6, 40);
delay(300);
digitalWrite(4, LOW);
analogWrite(5, 40);
digitalWrite(7, HIGH);
analogWrite(6, 40);
delay(500);
stp();
} 
void right()
{ 
sensor();
digitalWrite(4, HIGH);
analogWrite(5, 40);
digitalWrite(7, HIGH);
analogWrite(6, 40);
delay(300);
digitalWrite(4, HIGH);
analogWrite(5, 40);
digitalWrite(7, LOW);
analogWrite(6, 40);
delay(500);
stp();
} 
void forward()
{ 
while (sum != 2)
{ 
sum = 0;
sensor();
if (s1 == 1)
SpeedR = SpeedR + 10;
if (s2 == 1)
SpeedL = SpeedL + 10;
digitalWrite(4, HIGH);
analogWrite(5, SpeedL);
digitalWrite(7, HIGH); 
analogWrite(6, SpeedR);
sensor();
sum = s1 + s2;
SpeedL = 40;
SpeedR = 40;
} 
sum = 0;
stp();
} 
void revers()
{ 
sensor();
digitalWrite(4, LOW);
analogWrite(5, 40);
digitalWrite(7, HIGH);
analogWrite(6, 40);
delay(1000);
stp();
}