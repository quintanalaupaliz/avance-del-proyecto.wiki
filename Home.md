código de sistema de seguridad caja fuerte# 

#include <Password.h> 
#include <Keypad.h> 
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <Servo.h> 
LiquidCrystal_I2C lcd(0x27,16,2); 

Password password = Password( "1234" );

int LM35= A0;
int TempH = 28 ;
float Temp;       
int Entrada=1;
float Nivel;
int Lim=1000;
int salida=13;        
Servo servo1;  
int posicion;
int led = 13;
int led2= 3;
int led3=2;
int posi=0;
int i=0;
int pirPin = 7;
int p;
int x;
int errores;
const byte ROWS = 4; 
const byte COLS = 4; 
// Define the Keymap
char keys[ROWS][COLS] = {
  {'1','2','3','F'},
  {'4','5','6','E'},
  {'7','8','9','D'},
  {'A','0','B','*'}
};

byte rowPins[ROWS] = { 7,6,5,4 };
byte colPins[COLS] = { 11,10,9,8, };


Keypad keypad = Keypad( makeKeymap(keys), rowPins, colPins, ROWS, COLS );

void setup(){
  
  Serial.begin(9600);
  lcd.init(); 
  lcd.backlight();
  servo1.attach(12);
  posicion = 800;             
  posicion = map(posicion, 0, 1023, 0, 179);
  servo1.write(posicion);  delay(150);                   
  pinMode(led, OUTPUT);
  pinMode(pirPin, INPUT);
  digitalWrite(pirPin, LOW);
  pinMode(led2,OUTPUT);
  pinMode(led3,OUTPUT);
  keypad.addEventListener(keypadEvent); 
  char key = keypad.getKey();
}

void loop()
{
  
 if(errores>=3){
  password.set("4321");
  lcd.setCursor(0,0);
  lcd.print("Bloqueado");
  char key = keypad.getKey(); 
 
  if (key=='1' || key=='2' || key=='3' || key=='4' || key=='5' || key=='6' || key=='7' || key=='8' || key=='9' || key=='0'){
    lcd.setCursor(5+i,1);
    lcd.print("*");
    i++;
  }
  else
   if (key=='F' || key=='E' ||key=='D' || key=='C'|| key=='B')
   {
   lcd.print("");
   lcd.clear();
   }
 }
 
else
 {

   Temp=(5*analogRead(A0)*100/1023.0);
   Nivel = analogRead(Entrada);
  lcd.setCursor(0,0);
  if(Temp>TempH)
  {
  digitalWrite(salida,HIGH);
    delay(1000);
  digitalWrite(salida,LOW);
  }
  if(Nivel<Lim)
  {
   lcd.print("Vibracion alta!!");digitalWrite(led3,HIGH);
   delay(1000);
   digitalWrite(led3,LOW);
   password.reset();
   i=0;
    lcd.clear();
    
  }
  
  lcd.setCursor(0,0);
  lcd.print("Password:");
    char key = keypad.getKey();
    if (key=='1' || key=='2' || key=='3' || key=='4' || key=='5' || key=='6' || key=='7' || key=='8' || key=='9' || key=='0') {
    lcd.setCursor(5+i,1);
    lcd.print("*");
    Serial.println("*");
    i++;
  }
 }
}

else
 {

   Temp=(5*analogRead(A0)*100/1023.0);
   Nivel = analogRead(Entrada);
  lcd.setCursor(0,0);
  if(Temp>TempH)
  {
  digitalWrite(salida,HIGH);
    delay(1000);
  digitalWrite(salida,LOW);
  }
  if(Nivel<Lim)
  {
   lcd.print("Vibracion alta!!");digitalWrite(led3,HIGH);
   delay(1000);
   digitalWrite(led3,LOW);
   password.reset();
   i=0;
    lcd.clear();
    
  }
  
  lcd.setCursor(0,0);
  lcd.print("Password:");
    char key = keypad.getKey();
    if (key=='1' || key=='2' || key=='3' || key=='4' || key=='5' || key=='6' || key=='7' || key=='8' || key=='9' || key=='0') {
    lcd.setCursor(5+i,1);
    lcd.print("*");
    Serial.println("*");
    i++;
  }
 }
}

switch (keypad.getState()){
    case PRESSED:
    switch (eKey){
      case 'A':
      if (password.evaluate()){
        lcd.clear();
        lcd.setCursor(0,0);
         digitalWrite(led2, HIGH);
     delay(500);
     digitalWrite(led2,LOW);
     delay(500);
       digitalWrite(led2, HIGH);
     delay(500);
     digitalWrite(led2,LOW);
     delay(500);
        lcd.print("Desbloqueado");
        delay(500);
        password.set("1234");
        lcd.clear();
        errores=0;
        i=0;
        password.reset();
      }
      else
      {
      lcd.clear();
      lcd.setCursor(0,0);
      digitalWrite(led, HIGH);
      delay(500); 
      digitalWrite(led,LOW);
      delay(500);
      digitalWrite(led, HIGH);
      delay(500); 
      digitalWrite(led,LOW);
      delay(500);
      lcd.print("Error");
      delay(500);
      lcd.clear();
      i=0;
      password.reset();
      }
      break;
      
      
 case 'B': 
     Serial.println(posicion);
     if ((posicion<150)&&(posicion>30)){
void keypadEvent(KeypadEvent eKey){

  lcd.clear();
     lcd.print("Puerta cerrada");
     delay(750);
     lcd.clear();
     }




