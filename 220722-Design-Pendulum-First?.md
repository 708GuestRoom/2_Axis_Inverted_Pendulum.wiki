I think it might be good idea to design a two axis pendulum first. This means the joint as well as the mounting method for the encoders. Then, test with code and see if we can get 'real-time' angle measurements. We can use this opportunity to also calculate pendulum angular velocity.  
  
Then, I can make a simple one axis device to test with one of the motors to test coding methodologies for LQR. Some of the clearpath motors can take more than step and direction control, which might be helpful. Tuning with the chinese brushless servo might be a nightmare, perhaps not worth the cost savings... I'm trying to make shit that works.  
  
ClearPath product page:  
https://teknic.com/products/clearpath-brushless-dc-servo-motors/all-clearpath-models/  
  
Closed Loop stepper:  
https://www.amazon.com/gp/product/B079CCPCPQ?ie=UTF8&psc=1&linkCode=sl1&tag=clll016-20&linkId=99c066bc02caf6743c138cd685ae415c&language=en_US&ref_=as_li_ss_tl  
  
ODrive:  
https://odriverobotics.com/  
  
I need to start some deliverables relating to the pendulum, and while building that research how to control each of the three above motors as well as create a systems type document comparing the three. I have a feeling that I'll just buy all three and see how they compare.  
  
I also need to create a deliverable to nail down at least some programming methodologies, such as step/dir, using PWM, Arduino vs RPI vs PLC, how to get states, etc. They don't have to be polished, but I think at least some planning is in order here. 
  
