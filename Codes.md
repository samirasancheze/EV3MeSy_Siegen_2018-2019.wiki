While you are measuring the values of illuminace place the robot in white, in black and where you have 50% black and 50% white under the sensor,  and white down those measurements.

There are three differents ways to solve the problem:

by the moment we write this code 

Black 5-11
White 38-42
50/50 Black-White 25-29

1. ***Abrupt ajudgements***

While the robot is near the border line `il < 37 and il > 15` the robot is going to drive forward, if it turns right  `il >= 38` it have to come back and turns left but 
if it turns left (else statement) it have to come back and turns right. If it recieves completely black (il<3) it stops
```c
 def motors_velocity(il,dist):
	motor_base=1.3
	if il < 37 and il > 15 :	# robot sigue derecho
		motor_v_L=motor_base
		motor_v_R=motor_base
	elif il >= 38:	# robot desvia a derecha
		print('blanco')
		motor_v_L=-0.8
		motor_v_R= 0.8		
	else:		#robot desvia a izquierda
		print('negro')
		motor_v_L=0.8#motor_base+(correccion)
		motor_v_R=-0.8#-motor_base+(correccion)
	if il<3:
		motor_v_L=0
		motor_v_R=0		
	return motor_v_L, motor_v_R
``` 
Proportional 1

Proportional 2