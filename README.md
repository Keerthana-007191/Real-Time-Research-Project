# Real-Time-Research-Project
Intelligent Gas Leakage Detection and Gas Level Monitoring System with alerts
#include<LiquidCrystal_I2C.h>
LiquidCrystal_I2C lcd(0x27, 16, 2);

#include<SoftwareSerial.h>
SoftwareSerial gsm(2,3);

#define gas A0
int sense;
String status=" ";

#define buzzer 11  //change pin here

#define relay 8
#define fan 9

int a=0;

void setup()
{
  Serial.begin(9600);
  gsm.begin(9600);

  lcd.init();
  lcd.backlight();

  pinMode(gas,INPUT);
  pinMode(buzzer,OUTPUT);
  pinMode(relay,OUTPUT);
  pinMode(fan,OUTPUT);
  digitalWrite(buzzer,LOW);
  digitalWrite(relay,HIGH);
  digitalWrite(fan,LOW);

  lcd.clear();
  lcd.print(" GAS  DETECTION ");
  lcd.setCursor(0,1);
  lcd.print("POWER OFF SYSTEM");
  delay(1500);
}
void loop()
{
  sense=analogRead(gas);
  //sense=map(sense,0,1023,0,100);
 // Serial.print("GAS : ");Serial.println(sense);

  lcd.clear();
  lcd.print("GAS : ");lcd.print(sense);
  lcd.setCursor(0,1);
  lcd.print("STATUS :");lcd.print(status);
  delay(500);
  
  if(sense >= 50)
  {
   
    status="ALERT";
      lcd.setCursor(0,1);
      lcd.print("STATUS :");lcd.print(status);

    digitalWrite(buzzer,HIGH);
    digitalWrite(relay,HIGH);
    digitalWrite(fan,HIGH);
    Serial.println("AT+CMGF=1");    //To send SMS in Text Mode
    delay(1000);
    Serial.println("AT+CMGS=\"+919030293958\"\r"); // change to the phone number you using 
    delay(1000);
    Serial.println("Alert! gas detected...\n");//the content of the message
    delay(200);
    Serial.println((char)26);//the stopping character
    delay(1000);
    Serial.println((char)26);//the message stopping character
    delay(3000);
        digitalWrite(buzzer,LOW);
          lcd.setCursor(0,1);
lcd.print("SMS SENT        ");
delay(2000);
lcd.clear();

  }
  else
  {
    a=0;
    status="NORMAL";
    digitalWrite(buzzer,LOW);
    digitalWrite(relay,LOW);
    digitalWrite(fan,LOW);
  }
 /* if(a==1)
  {
    call();
  }*/
}
void call()
{
  lcd.clear();
  lcd.print("      ALERT     ");
  lcd.setCursor(0,1);
  lcd.print("  SENDING  SMS  ");
  delay(300);
  
  gsm.println("AT+CMGF=1"); 
  delay(1000);
  gsm.println("AT+CMGS=\"+919030293958\"\r"); 
  delay(1000);
  gsm.println("gas detected"); 
  delay(1000);
  gsm.println((char)26); 
  delay(1000);
   gsm.println((char)26); 
  delay(1000);
  /*gsm.println("AT");
  delay(1000);

  gsm.println("AT");
  delay(1000);
  gsm.println("AT+CMGF=1"); 
  delay(1000);
  gsm.println("AT+CMGS=\"+919030293958\"\r"); 
  delay(1000);
  gsm.println("gas detected2"); 
  delay(1000);
  gsm.println((char)26); 
  delay(1000);
  gsm.println((char)26); 
  delay(1000);
  /*gsm.println("AT");
  delay(1000);
  
  Serial.println("SMS Sent!");
  
  gsm.println("AT");
  delay(1000);
  gsm.println("ATD9030293958;");
  delay(10000);
  gsm.println("ATH");
  delay(1000);

  /*gsm.println("AT");
  delay(1000);
  gsm.println("ATD8374017275;");
  delay(40000);
  gsm.println("ATH");
  delay(1000);*/

  lcd.clear();
  lcd.print("      ALERT     ");
  lcd.setCursor(0,1);
  lcd.print("    SMS SENT    ");
  delay(300);
}
