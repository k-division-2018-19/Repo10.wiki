## **Subsystem name:**
Game initiation subsystem
## **Fabrication plan**
Game initiation sub-system consists of sensing presence of token and allowing the player to control the board. So most of the circuits is present here. And since foam sheet is easy to handle (cutting, gluing, etc) it was decided that the box to store the circuits,house IR sensor, and LCD display would be made of 3mm thick foam board. Token slot was cut into after making the box. Arduino mega 2560 and IR sensor were housed first. Buzzer was fit into later. The remaining connection (regarding servos, power supply, and LCD) were then made. Later LCD screen was fit onto the lid of this box so as to make the visibility of game status easier.  
## **Interaction aspect details**
1.Token inserted into the slot is sensed by IR sensor and the player can control the board with help of push buttons and servos.

2. External electrical power is supplied to Arduino micro-controller which lightens LCD and activates IR sensor.

3. The code for IR sensor sends data to LCD which displays game initiation step. 

## **Program**

#include <LiquidCrystal_I2C.h>

#include <Wire.h>

I2C pins declaration

LiquidCrystal_I2C lcd(0x27, 16, 2);

time

unsigned long startTime=0;

void setup() 

{

  //LCD

  lcd.init();//Initializing display

  lcd.backlight();//To Power ON the back light

}

void loop() 

{

    

    int IR_state = digitalRead(10);

    noTone(buzzer);

   // lcd.clear();

    lcd.setCursor(036,0); //Defining positon to write from first row,first column .

    

    if(st==0)

    {

      lcd.clear();

      lcd.print(" ENTER TOKEN");}

      if(IR_state==0)

      {

        if(STOP==0)

        TIME=millis()-startTime;

        else

        TIME=0;

        if(st==0)

        {

          lcd.clear();

          lcd.print(" GAME BEGIN");


        }

        st++;

        lcd.setCursor(0,0); //Defining positon to write from first row,first column .

        Serial.print("Time= ");

        if(STOP==0)

        {              

          //read button values

          // perform the action by moving the specific servo in right direction

          //increment time

        }

      }

}`
 

## **Built sub system photo**
![1](https://user-images.githubusercontent.com/47032237/57250020-1aca0b00-7064-11e9-873d-74aed10cfe90.jpg)
![2](https://user-images.githubusercontent.com/47032237/57250023-1b62a180-7064-11e9-94d6-aebfd93fddf3.jpg)
