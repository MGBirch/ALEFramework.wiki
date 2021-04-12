# ALE FRAMEWORK

## Agent():
## __init__(String[] movementDeviceNames, String objectName)

The Agent is the basic class which allows the robot to perform basic behavioural aspects. It requires 2 parameters the Agent's movement devices names (With the left side first, followed by the right side), and the name of the robot that is utilising the Class.

### multiMoveMotorPos(String[] devices, flaot dPos):

With an input of a list of movement devices and a position to set the devices to, all devices in the list will be set to that position.

### setMultiMotorVel(String[] devices, float vel):

With an input of a list of movement devices and a velocity to set the devices speed to, all devices in the list will be set to that velocity.

### getEnergy()

returns the current energy amount of the agent

### setEnergy(int energy)

Passing in an energy amount the user can set the energy of the Agent.

### eat(String preyName)

Taking a name of another Agent the agent will be removed from its current location and put in a different location on the map.

### checkEnergyCollision(String[] preyNames)

The Method will return True if another Agent within the list of string is within 0.3 meters of the current agent, and return False if otherwise.

### getPosition(String name)

Given a name of an Agent the method will return its position.

### checkObstacle()

Returns 1 if an obstacle is on the left of the Agent, returns 2 if an object is on the right of an Agent and returns False if no sensor has been hit.

### checkRecogniseSource()

Returns an angle if the camera module and recognition module finds a recognisable object, and returns False if no recognisable object is found.

### getMotorDevices()

returns the motor devices that the Agent is using.

### avoidObstacle(int value)

Takes in a value 1 or 2, then will call a 'turnRight' method or a 'turnLeft' method. This works best with the AgentVehicle and AgentLegged classes used within this framework.

## AgentVehicle

### __init__(String[] movementDeviceNames, float turnSpeed, float forSpeed, String objName)

The AgentVehicle class uses rotational wheel motors to be able to move the Agent around the environment. The speed of the movement will be determined by the 'turnSpeed' and 'forSpeed' variable. These variable should be between the values 0.0 and 1.0 as they are a percentage of the maximum velocity speed.

### moveForward()

This will use the movement devices and set their velocity to the 'forSpeed' mulitplied by the MAX_SPEED.

### moveBackward()

This will use the movement devices and set their velocity to the 'forSpeed' mulitplied by the 'LOW_SPEED'.

### turnSlowLeft()

This will set the movement devices of the Vehicle Agent to turn left slowly.

### turnSlowRight()

This will set the movement devices of the Vehicle Agent to turn right slowly.

### turnLeft()

This uses the 'turnSpeed' to set the left side of the vehicle to be moving forward, and the right side of the vehicle to be moving backwards.

### turnRight()

This uses the 'turnSpeed' to set the right side of the vehicle to be moving forward, and the left side of the vehicle to be moving backwards.

### setWheelSpeed(String wheelName, int velocity)

Takes in a Wheel/Device name and will set the wheel's velocity to be the velocity parameter passed in.

## AgentLegged

## VehiclePredator

## LeggedPredator

## VehiclePrey

## LeggedPrey

