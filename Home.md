ECE-personal-final wiki!

#Problem discription
The project uses processing software to control the motor car. On PC, there will be a window created by processing. The window will show up several buttons so that user could click the button to control the car. In the project, it will use the following materials: arduino board, 4wd motor car(replaced by one DC motor, 4 LEDs and L293D H bridge), a speaker, processing software, arduino software. 


# building discription
On the motor car, there is a battery control at the top side so that the switch chould turn on or off the voltage supply to the Dual H bridge module in the car. Inside of the motor car, there are 4 DC motors placing at the 4 corners. The two wheels at the same side of the car will connect their positive together to one output of the H bridge module. Their negative will connect together to another output. The other side two wheels will build at the same way.  The H bridge module's 5v port will connect to the swicth and the ground port will connect to the ground of the arduino.

However, due to the no work of the motor car, I try to use the L293D module to do the same job. I use 4 LEDs placing on the 4 output of arduino to show the signal that should be sent to the motor car. Since I have only one motor, the motor will connect to the L293D. When testing, once a command is entered, the two inputs of the motor will connect to one pair of the output of arduino. Once clearify the motion, the other two inputs will connect to another pair. To show the performance of the motor with a fan on it, there should be a block there to slow down the motion and show the direction of the movement.

There is also a speaker to perform when user want to give a notation to surround. 

#code discription and added value
In the arduino part, the program will receive the data from the serial. The data will have a respond when it is valid char, such as"w" as forward method ,"a" as turn left method, "s" as back method, "s" as turn right method, "x" as stoop method, "t" as tone method. This part will compile into arduino board first.

In the processing part, it will create a window so that there are 7 rectangles there. When mouse clicking on the part of the rectangles, it will generate certain char data into serial port.

#what the project could do further
Once solving the motor car problem, there is a code command that makign the arduino sending some messsage to processing. It is possible to add the ultrasonic sensor and give a message on PC to remind user. In addition to that there could be other sensors independent from arduino, such as kinect that could connect to PC. Processing is able to recieve the data from it to give other kinds of command to arduino.


# building cost
  The project started from april  to May, about one month.
  arduino board package  $48.
  4WD motor car with dual H bridge $60.


#Citation
https://processing.org/examples/button.html       // processing software use

http://www.geek-workshop.com/thread-7297-1-1.html // java interaction with arduino