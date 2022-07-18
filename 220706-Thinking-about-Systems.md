Top to do: Nail down what phase 1 is and input into projects/issues, lay out project components in Wiki, decide between servo and encoded stepper, simulink/matlab with arduino (LQR methodology)

Issues will be tasks by phase  
  
Projects will be components, maybe star the components that are broken up into high level steps  
  
or  
  
**Projects and issues will be tasks**  
  
**Wiki will be components, maybe star the components that are broken up into high level steps, update the completed components/tasks with dates, label the components/tasks in wiki so that they correspond to an issue, all issues must be connect to something on the wiki**  
  
Issues will be a consolidated log of progress  
  
Should <>Code be organized by **phase** or by components? Seems like classically, it's separated by phase.  
 
Need to at least nail down LQR methodology before buying and building. Need to know system's position, velocity of base and angle, angular velocity of pendulum.  
  
Of the two final options pointed out in the log from 7/5, the servo will be referred to as a servo and the stepper-servo will be referred to as an encoded stepper. The servo, if I understand it correctly, is actually a brushless DC motor and encoder using PID to act as a servo. If using the servo, it will be geared down to 1:3 or 1:4 because the torque is a constant 1.2Nm for 0 to 3000 rpm.   
  
Some questions from the above arise with the motors being considered. Do either the servo or the encoded stepper feed their position to the Arduino?  
  
Same problems from the capstone, how to accelerate two stepper motors separately while also keeping track of current location, velocity all while calculating new accelerations based on LQR K gains. If committed to using one Arduino, I think the key is to use the tone function or to use Simulink and MATLAB.  
  
Should I just one one Arduino per axis? That would likely be the easiest solution.    