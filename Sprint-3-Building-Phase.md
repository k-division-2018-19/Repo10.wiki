## **Subsystem name:**
Display subsystem
## **Fabrication plan**
Display subsystem consists of buzzer and a LCD to display after game is over. Buzzer was connected to arduino and placed inside the box made in subsystem 1.  
## **Interaction aspect details**

1.Once the player begins game, time is kept accounted. After 30 seconds, the buzzer beeps indicating game end and thereby interacting with sub system 2 and 1 through data.

2. The LCD displays game end text and thus interacting with Subsystem 1 through data.
## **Program**

cutout=30000

if(TIME>cutout)

    { 
               
                Serial.print("Time has ended");

                lcd.clear();

                lcd.print("GAME OVER");

                tone(buzzer,1001);

                delay(3000);

                noTone(buzzer);
                
    }
    

## **Built sub system photo**

![1](https://user-images.githubusercontent.com/47032237/57250020-1aca0b00-7064-11e9-873d-74aed10cfe90.jpg)
![2](https://user-images.githubusercontent.com/47032237/57250023-1b62a180-7064-11e9-94d6-aebfd93fddf3.jpg)
