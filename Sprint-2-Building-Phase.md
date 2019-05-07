## **Subsystem name:**
Game processing
## **Fabrication plan**
Game processing sub-system consists of moving the maze using servos. This is achieved with help of push buttons.
two wooden planks were used to hold the axes. Aluminium metal stripes were cut into required size and bent into square shapes for x axis frame, y axis frame, and outer frame. Holes were drilled into y axes for servo one placing that controls x axis frame. Then another set of holes were drilled into the outer frame to place another servo which controls y axis frame. The frames with servos placed were fit properly and then this system was placed on the two wooden planks for movement as well as balancing the frames. 
Control system has four push buttons. Two buttons used to control each servo. A game console was created using  mm foam board since it is light and easy to handle. Holes were drilled into the console for push buttons. The push buttons were then placed in order (up, right,left,down,and left). This was later integrated to circuits in sub-system 1.
## **Interaction aspect details**


 1.The player has to move the ball from start point to end point by controlling the axis frames. The ball interacts with 
 the board. 

2. The buttons interact with servos through Arduino mega micro controller.

3. External electrical energy is supplied to Servos. This is converted to mechanical energy by moving the servo motors. 

## **Program** 

#include <Servo.h>

Servo s1;

Servo s2;

int pos1 = 90;

int pos2=90;

//buttons
`
int bs1,bs2,bs3,bs4;

void setup() 

{

Serial.begin(9600);

//servos

s1.attach(7);

s2.attach(6);

s1.write(90);

s2.write(90);

//buttons

pinMode(2,INPUT);

pinMode(3,INPUT);

pinMode(4,INPUT);

pinMode(5,INPUT);

}

int i;

void loop() 

{

if(IR_state==0)

{

       int bs1=digitalRead(2);

      int bs2=digitalRead(3);

      int bs3=digitalRead(4);

      int bs4=digitalRead(5);

      if(bs1==LOW)

        {

          if(pos1<120)

              {

                   for(i=0;i<=15;i++)

                    {

                      s1.write(pos1+i);

                      delay(15);

                    }

                    pos1=pos1+15;           

              }

              digitalWrite(2,HIGH);

        }

        else if(bs2==LOW)

        {

          if(pos1>50)

          {

            for(i=0;i>=-15;i--)

            {

            s1.write(pos1+i);

            delay(15);

            }

            pos1=pos1-15;

          }

        digitalWrite(3,HIGH);

        }

       else if(bs3==LOW)

        {

          if(pos2<120)

          {

            for(i=0;i<=15;i++)

            {

              s2.write(pos2+i);

              delay(15);

              }

              pos2=pos2+15;

          }

         digitalWrite(4,HIGH);

        }

        else if(bs4==LOW)

        {

          if(pos2>60)

          {

            for(i=0;i>=-15;i--)

            {

              s2.write(pos2+i);

              delay(15);

              }

              pos2=pos2-15;

          }

         digitalWrite(5,HIGH);

        }        

    }

}


## **Built sub system photo**
![1](https://user-images.githubusercontent.com/47032237/57250018-1a317480-7064-11e9-8ed4-cf5010abd961.jpg)
![2](https://user-images.githubusercontent.com/47032237/57250021-1aca0b00-7064-11e9-9271-14f52b1adf09.jpg)
![3](https://user-images.githubusercontent.com/47032237/57250022-1b62a180-7064-11e9-9702-365d0bc9e32c.jpg)
![4](https://user-images.githubusercontent.com/47032237/57250024-1bfb3800-7064-11e9-9605-29ebf1bcbb05.jpg)