Separate the To Do list with the components list. Components in wiki and to do with projects?  
  
Found some projects about inverted pendulums below:  
https://github.com/VinF/deer/wiki/Pendulum-environment  
https://github.com/TimotheeSimon/PenduleInverse  
https://github.com/0x0agon/2-axis-inverted-bot  
  
Watched: https://www.youtube.com/shorts/R6xj4DXLEck for inspiration. They8 are using stepper motors and I think encoders for the angles. They are using one motor per axis. The motor is connected to the axis with a pulley coupler. The pulley coupler is attached to an axle that spans the perpendicular length of axis. The axle connects the two sides of the axis together. Each axis is controlled by its own Arduino. This makes me wonder if switching away from CoreXY might be the move. Using two Arduinos is mutually exclusive to using two Arduinos. Using two Arduinos simplifies coding, but significantly decreases power and component efficiency due to not using CoreXY. I think my implementation of the two axis code onto one Arduino during capstone should be viable for this project. 

