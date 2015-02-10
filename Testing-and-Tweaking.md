### Robot
**RobotInit** - Determine when each subsystem should be enabled.
* Both carriage and lift inits should be done by Autonomous script, to control when these movements occur.
* TeleOp should do these inits if not already done
* When should compressor start?  On robotInit?  Will it intefere with the Gyro calibration?

**Teleop Mode**
* 2nd Xbox controller for Claw control.
* Setup driving for 2nd controller, when 1st controller has 0 for all 3 drive inputs.

### DriveTrain
* hDrive - Recoded to split heading hold logic out to separate method.  Test heading hold.
* Acceleration curves - Tune to protect tote balance
* RotateLeft90 - Prove that hDrive recognizes new heading and holds it.
* Test Move methods (forward/backward/left/right)
* Tune PIDs of move methods.  
* Test distance measuring accuracy of Move methods.
* Should AccelCurves be part of Move methods?  If so, add to setMotors method and remove from hDrive.

**Test Mode**
* Use test mode to do some testing of autonomous methods, such as dt.moveForward(12)

**Autonomous Mode**
* Test that it runs the select play from the playbook

**Disabled Mode**
* Verify play selection updates fine.

**SmartDashboard**
* Remove all unused fields from window
* Still using for testing, so it will continue to get messy
* Need to finalize a layout to support driving and common troubleshooting.  What values satisfy these needs.
* Setup Camera display

### Lift
* Does Release work properly when at level 0?  Needs to go to lower limit to be effective.
* Does Release work properly on stacks 1 to 6 totes high?
* How do we manage the 6" step.  Should Level 1 be high enough for step?
* Test FreeMove method
* Test level 0 for proper drag resistance
* Should we increase lift speed MAX_IPS?  Don't sacrifice stability. Retune PID as necessary.

### Claw
**Carriage**
* Test limit switch
* Test carriage init
* Test distance measure accuracy of encoder
* Determine lower limit distance and code to it for safe travel
* Determine "safe" height for when hand is in non-horizontal.
* Test code for "safe" height automatic adjustment
* Determine "safe" max height for when forebar is up.  
* Code to force carriage into "safe" position for forebar.

**Mast**
* Noticed false double toggles. Is toggle best solution, or would In/Out dedicated buttons be better?

**Forebar**
* Retest when new solenoid arrives
* Test that robot stays below max height when forebar goes up (carriage automatically adjusts).

**Wrist**
* How do we sense orientation?  2 or 3 Limit switches?  Need potentiometer?
* What controls make sense? Left/Right triggers (variable speed) or bumpers (full speed only)
* Can we test without limit protection in place?

**Hand**
* Test open and close.

###Auto Mode###
* What commands are not yet coded?  Consider each subsystem functions.
* Verify each Command has a subsystem method available.
* Test each Command.  Consider building a long with all commands and 5 second wait between them.
* What Inits should autonomous perform? This is most important for Lift and Carriage, but includes Gyro. Be sure Teleop is ready to go.
* Load playbook from file
* Learn how to SSH into roboRIO