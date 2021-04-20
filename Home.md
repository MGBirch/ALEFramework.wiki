# ALE FRAMEWORK

## Agent():
## __init__(String[] movementDeviceNames, String objectName)

The Agent is the basic class which allows the robot to perform basic behavioural aspects. It requires 2 parameters: the Agent's movement device names (With the left side first, followed by the right side), and the name of the robot that is utilising the Class.

### multiMoveMotorPos(String[] devices, float dPos):

With an input of a list of movement devices and a position to set the devices to, all devices in the list will be set to that position.

### setMultiMotorVel(String[] devices, float velocity):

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

### setMaxEnergy(float energy)

Takes in an energy value and sets the max amount of energy an Agent can have.

### setConsumptionEnergy(float energy)

takes in an energy value and sets the energy it gains for consuming a prey.

## AgentVehicle(Agent)

### __init__(String[] movementDeviceNames, float turnSpeed, float forSpeed, String objName)

The AgentVehicle class uses rotational wheel motors to be able to move the Agent around the environment. The speed of the movement will be determined by the 'turnSpeed' and 'forSpeed' variable. These variable should be between the values 0.0 and 1.0 as they are a percentage of the maximum velocity speed.

### moveForward()

This will use the movement devices and set their velocity to the 'forSpeed' multiplied by the MAX_SPEED. This uses the velocity of the rotational motor.

### moveBackward()

This will use the movement devices and set their velocity to the 'forSpeed' multiplied by the 'LOW_SPEED'. This uses the velocity of the rotational motor.

### turnSlowLeft()

This will set the movement devices of the Vehicle Agent to turn left slowly. This uses the velocity of the rotational motor.

### turnSlowRight()

This will set the movement devices of the Vehicle Agent to turn right slowly. This uses the velocity of the rotational motor.

### turnLeft()

This uses the 'turnSpeed' to set the left side of the vehicle to be moving forward, and the right side of the vehicle to be moving backwards. This uses the velocity of the rotational motor.

### turnRight()

This uses the 'turnSpeed' to set the right side of the vehicle to be moving forward, and the left side of the vehicle to be moving backwards. This uses the velocity of the rotational motor.

### setWheelSpeed(String wheelName, int velocity)

Takes in a Wheel/Device name and will set the wheel's velocity to be the velocity parameter passed in.

## AgentLegged(Agent)

### __init__(String[] movementDeviceNames, float turnSpeed, float forSpeed, String objName)

The AgentLegged class uses rotational motors to be able to move the Agent around the environment. The speed of the movement will be determined by the 'turnSpeed' and 'forSpeed' variable. These variable should be between the values 0.0 and 1.0 as they are a percentage of the maximum velocity speed. It will then set the position of the motor to move around the environment.

### moveForward()

This will use the movement devices and set their velocity to the 'forSpeed' multiplied by the MAX_SPEED. This uses the position of the rotational motor.

### moveBackward()

This will use the movement devices and set their velocity to the 'forSpeed' multiplied by the 'LOW_SPEED'. This uses the position of the rotational motor.

### turnSlowLeft()

This will set the movement devices of the Vehicle Agent to turn left slowly. This uses the position of the rotational motor.

### turnSlowRight()

This will set the movement devices of the Vehicle Agent to turn right slowly. This uses the position of the rotational motor.

### turnLeft()

This uses the 'turnSpeed' to set the left side of the vehicle to be moving forward, and the right side of the vehicle to be moving backwards. This uses the position of the rotational motor.

### turnRight()

This uses the 'turnSpeed' to set the right side of the vehicle to be moving forward, and the left side of the vehicle to be moving backwards. This uses the position of the rotational motor.

### limbForward90(String limbName)

Takes the limb's name as a parameter and will rotate that limb forwards 90 degrees.

### limbBackwards90(String limbName)

Takes the limb's name as a parameter and will rotate that limb backwards 90 degrees.

### limbForwardRotation(String limbName)

Takes the limb's name as a parameter and will rotate that limb forwards 1 full rotation.

### limbBackwardRotation(String limbName)

Takes the limb's name as a parameter and will rotate that limb backwards 1 full rotation.

### limbRotation(String limbName, float rotationAmount)

Takes the individual name of the Agent's limb and the rotational value (radians) as the input then will rotate that limb by the rotational amount.

## VehiclePredator(AgentVehicle)

### __init__(String[] movementDeviceNames, float turnSpeed, float forSpeed, String objectName, String[] preyName)

The VehiclePredator class supplies a basic behavioural attitude for a predator, whereby when the Agent sees a prey it will chase it and avoid obstacles within its way.

### predBehaviour()

The basic predator behaviour for the vehicle will call the energy collision method using the list of preys, the move forward method, the check obstacle method, then call the chase method if an object is recognised.

### chase(float angle)

The chase method takes an angle, which can be retrieved from the 'checkRecogniseSource' method, and will then turn the Agent in that direction.

### setFocusAngle(float angle)

Allow the user to set the angle of which an Agent focuses on its recognised object. This decides when an Agent is considered to be focused on the angle.

## LeggedPredator(AgentLegged)

### __init__(String[] movementDeviceNames, float turnSpeed, float forSpeed, String objectName, String[] preyName)

The LeggedPredator class supplies a basic behavioural attitude for a predator, whereby when the Agent sees a prey it will chase it and avoid obstacles within its way.

### predBehaviour()

The basic predator behaviour for the vehicle will call the energy collision method using the list of preys, the move forward method, the check obstacle method, then call the chase method if an object is recognised.

### chase(float angle)

The chase method takes an angle, which can be retrieved from the 'checkRecogniseSource' method, and will then turn the Agent in that direction.

### setFocusAngle(float angle)

Allow the user to set the angle of which an Agent focuses on its recognised object. This decides when an Agent is considered to be focused on the angle.

## VehiclePrey(AgentVehicle)

### __init__(String[] movementDeviceNames, float turnSpeed, float forSpeed, String objectName, String[] food)

The VehiclePrey class uses a basic behavioural attitude for a prey, whereby when the Agent sees a recognised object it will run away.

### preyBehaviour()

This class will check for energy collision, check for obstacles, check if it recognises a source, and if it does it will then call the run method.

### run(float angle)

The run class takes an angle and will turn away from that object that is recognised.

## LeggedPrey(AgentLegged)

### __init__(String[] movementDeviceNames, float turnSpeed, float forSpeed, String objectName, String[] food)

The VehiclePrey class uses a basic behavioural attitude for a prey, whereby when the Agent sees a recognised object it will run away.

### preyBehaviour()

This class will check for energy collision, check for obstacles, check if it recognises a source, and if it does it will then call the run method.

### run(float angle)

The run class takes an angle and will turn away from that object that is recognised.

