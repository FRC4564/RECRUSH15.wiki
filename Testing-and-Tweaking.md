### DriveTrain
* hDrive - Recoded to split heading hold logic out to separate method.  Test heading hold.
* Acceleration curves - Tune to protect tote balance
* RotateLeft90 - Prove that hDrive recognizes new heading and holds it.
* Test Move methods (forward/backward/left/right)
* Tune PIDs of move methods.  
* Test distance measuring accuracy of Move methods.
* Should AccelCurves be part of Move methods?  If so, add to setMotors method and remove from hDrive.


### Robot
**Initialization** - Determine when each subsystem should be enabled.* Both carriage and lift inits should be done by Autonomous script, to control when these movements occur.
* TeleOp should do these inits if not already done
* When should compressor start?  On robotInit?  Will it intefere with the Gyro calibration?

### Lift

### Claw
**Carriage**
*Test limit switch
*Test carriage init
*Test distance measure accuracy of encoder
*Determine lower limit distance and code to it for safe travel

