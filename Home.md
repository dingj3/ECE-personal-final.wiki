ECE-personal-final wiki!

#Problem discription
The project uses processing software to control the motor car. On PC, there will be a window created by processing. The window will show up several buttons so that user could click the button to control the car. In the project, it will use the following materials: arduino board, 4wd motor car(replaced by one DC motor, 4 LEDs and L293D H bridge), a speaker, processing software, arduino software.

# building discription
On the motor car, there is a battery control at the top side so that the switch chould turn on or off the voltage supply to the Dual H bridge module in the car. Inside of the motor car, there are 4 DC motors placing at the 4 corners. The two wheels at the same side of the car will connect their positive together to one output of the H bridge module. Their negative will connect together to another output. The other side two wheels will build at the same way.  The H bridge module's 5v port will connect to the swicth and the ground port will connect to the ground of the arduino.

However, due to the no work of the motor car, I try to use the L293D module to do the same job. I use 4 LEDs placing on the 4 output of arduino to show the signal that should be sent to the motor car. Since I have only one motor, the motor will connect to the L293D. When testing, once a command is entered, the two inputs of the motor will connect to one pair of the output of arduino. Once clearify the motion, the two inputs will connect to another pair.

There is also a speaker to perform when user want to give a notation to surround. 

#arduino code 
         int pinI1=4;     
    int pinI2=5;      
    //#define  speedpin 10  
    int pinI3=6;     
    int pinI4=7;   
    int pinI5=8;  
    //#define  speedpin1 6   
    //#define SPEED    150 

    // this part is about the wiki module to make a connection to java program, since I deleted it , this part is          useless.
    //IPAddress serverIP(192,168,0,1);
    //int serverPort=1981;
    //EthernetServer server(serverPort);
    //int figureRecieve;

    char opt = 'w' ; 
    void setup()
    {  
      Serial.begin(9600);
      pinMode(pinI1,OUTPUT);       
      pinMode(pinI2,OUTPUT);
      //pinMode(speedpin,OUTPUT);
  
      pinMode(pinI3,OUTPUT);      
      pinMode(pinI4,OUTPUT);
     // pinMode(speedpin1,OUTPUT);
    }
 
 
    void loop()
    {
     // EthernetClient client=server.available();
     // if(client){
     //   String clientMsg="";
     //   while(client.connected()){
     //     if(client.available()){  
      //    opt=client.read();
      //    Serial.println(opt);
      //      }
     //   }
    //  }
     // delay(1);
     // client.stop();

      delay(1000);
      if(Serial.available() > 0) {
      Serial.println("enter number");
     opt = Serial.read();
     }
        switch(opt)
        {
          case 'w':
            Straight(200);
            break;
          case 'a':
        zuozhuan(200);
        break;
      case 's':
        Retreat(200);
        break;
      case 'd':
        youzhuan(200);
        break;
      case 'x':
        Stop(200);
        break;
      case 'b':
        Retreat(200);
        break;
      case't':
        sound(200);
        break;
        
      default:
       break;
    }
    Serial.flush();
    }
 
  

     void Straight(int time)
     {
     //analogWrite(speedpin,SPEED);
     //    analogWrite(speedpin1,SPEED);
     
     digitalWrite(pinI4,HIGH);
     digitalWrite(pinI3,LOW);
     
     digitalWrite(pinI1,HIGH);
     digitalWrite(pinI2,LOW);     
     delay(time);
     }
 
 
     void youzhuan(int time)
     {
     //  analogWrite(speedpin,SPEED);
    // analogWrite(speedpin1,SPEED);
     
     digitalWrite(pinI4,HIGH);
     digitalWrite(pinI3,LOW);
     
     digitalWrite(pinI1,LOW);
     digitalWrite(pinI2,HIGH);     
     delay(time);
     }
 
 
     void zuozhuan(int time)
     {
     //  analogWrite(speedpin,SPEED);
     //  analogWrite(speedpin1,SPEED);
     
     digitalWrite(pinI4,LOW);
     digitalWrite(pinI3,HIGH);
     
     digitalWrite(pinI1,HIGH);
     digitalWrite(pinI2,LOW);     
     delay(time);
     }
 
 
     void Retreat(int time)
     {
     //  analogWrite(speedpin,SPEED);
     //  analogWrite(speedpin1,SPEED);
     
     digitalWrite(pinI4,LOW );
     digitalWrite(pinI3,HIGH);
     
     digitalWrite(pinI1,LOW);
     digitalWrite(pinI2,HIGH);
 
     delay(time);
     }

     void Stop(int time)
    {
     digitalWrite(pinI4,LOW);
     digitalWrite(pinI3,LOW);
     
     digitalWrite(pinI1,LOW);
     digitalWrite(pinI2,LOW);
     delay(time);
 
     }
     void sound(int time){
      tone(pinI5,3000);
      noTone(pinI5);
      delay(time);
      }

#processing code
    import processing.serial.*;

    Serial myPort;
 
    int recta1,rectb1;
    int recta2,rectb2;
    int recta3,rectb3;
    int recta4,rectb4;
    int recta5,rectb5;
    int recta6,rectb6;
    int recta7,rectb7;
    int rectSize = 90;     // Diameter of rect
    int x,y;

    void setup() {
    size(1000,500);
    recta1=0;
    rectb1=height/2-rectSize/2;
    recta2=recta1+100;
    rectb2=height/2-rectSize/2;
     recta3=recta2+100;
    rectb3=height/2-rectSize/2;
    recta4=recta3+100;
    rectb4=height/2-rectSize/2;
    recta5=recta4+100;
    rectb5=height/2-rectSize/2;
    recta6=recta5+100;
    rectb6=height/2-rectSize/2;
    recta7=recta6+100;
    rectb7=height/2-rectSize/2;
  
    myPort = new Serial(this, "COM3", 9600);
    }

      void draw() {
  
 
     stroke(255);
      rect(recta1,rectb1,rectSize, rectSize);
      rect(recta2,rectb2,rectSize, rectSize);
      rect(recta3,rectb3,rectSize, rectSize);
      rect(recta4,rectb4,rectSize, rectSize);
       rect(recta5,rectb5,rectSize, rectSize);
        rect(recta6,rectb6,rectSize, rectSize);
         rect(recta7,rectb7,rectSize, rectSize);
 
 
      if(mousePressed){
          x= mouseX;y=mouseY;
         
         
         
         if(x>recta1 &&x<recta1+90 && y>rectb1 && y<rectb1+rectSize){
          myPort.write('w');
        }
         if(x>recta2 &&x<recta2+90 && y>rectb1 && y<rectb1+rectSize){
          myPort.write('a');
        }
        if(x>recta3 &&x<recta3+90 && y>rectb1 && y<rectb1+rectSize){
          myPort.write('s');
        }
        if(x>recta4 &&x<recta4+90 && y>rectb1 && y<rectb1+rectSize){
          myPort.write('d');
        }
         if(x>recta5 &&x<recta5+90 && y>rectb1 && y<rectb1+rectSize){
          myPort.write('x');
        }
         if(x>recta6 &&x<recta6+90 && y>rectb1 && y<rectb1+rectSize){
          myPort.write('b');
        }
          if(x>recta7 &&x<recta7+90 && y>rectb1 && y<rectb1+rectSize){
          myPort.write('t');
        }
       }  
     }

# building cost
  The project started from april  to May, about one month.
  arduino board package  $48.
  4WD motor car with dual H bridge $60.


#Citation
https://processing.org/examples/button.html       // processing software use
http://www.geek-workshop.com/thread-7297-1-1.html // java interaction with arduino