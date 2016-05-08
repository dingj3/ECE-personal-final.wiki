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