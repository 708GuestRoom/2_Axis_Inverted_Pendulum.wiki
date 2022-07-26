I have settled on ODrive for now. I will build a 1 axis prototype with an ODrive and get that to balance.  
  
Output velocity to ODrive, use the attached encoder to read position. Assume that the output velocity matches the BLDC velocity. Read theta and theta dot using encoders on the pendulum. Multiply the values by the K gains from LQR. I'm pretty sure using an encoder on the motor shaft in the Capstone project setup would have solved it not working.  
 
Can also output acceleration to Odrive, calculate velocity from encoder or from code, read position, read theta, calculate theta dot from encoder.  
  
Must also buy an IR sensor (https://www.adafruit.com/product/164) to verify distance, velocity, and acceleration. 