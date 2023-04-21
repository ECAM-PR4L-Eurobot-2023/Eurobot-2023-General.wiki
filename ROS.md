Robot Operating System (ROS).

# Topics

## Flash-McQueen

> **_NOTE:_** About the unit. For the distance, if it is not specified then the value represents ticks. For the angle, if the unit is not speecified then the value represents radians.

### Message

Kill all actuators

```
topic: /end
direction: (ROS -> Robot)
structure:
   Empty
```


Set the displacement action.

```
topic: /robot/data/displacement/set
direction: (ROS -> Robot)
structure:
  angle-start: float
  angle-end: float
  distance: float
```

Set the absolute position. Generally used at the start of the software to set its start position.

```
topic: /robot/data/position/set
direction: (ROS -> Robot)
structure: 
  x: int
  y: int
```


Set the angle of the robot in degrees.

```
topic: /robot/data/rotation/set
direction: (ROS -> Robot)
structure: 
  angle: float
```

Order the robot to advance from a specific distance given in number of ticks.

```
topic: /robot/data/distance/set/ticks
direction: (ROS -> Robot)
structure: 
  ticks: int
```

Order the robot to advance from a specific distance given in number of mm.

```
topic: /robot/data/distance/set/mm
direction: (ROS -> Robot)
structure: 
  mm: int
```

Advertize that the robot is at the specified position.

```
topic: /robot/data/distance/reach
direction: (Robot -> ROS)
structure:
  <empty>
```

Urgency stop occured.

```
topic: /robot/urgency-stop
direction: (Robot -> ROS)
structure:
  reason: int
```

Current data of the robot.

```
topic: /robot/data/all
direction: (Robot -> ROS)
structure:
  x: int
  y: int
  angle: float
```

```
topic: /robot/stop
direction: (ROS -> Robot)
structure: <empty>
```

Set the PID parameters for the left wheel.

```
topic: /robot/pid/wheel/left/set
direction: (ROS -> Robot)
structure:
  Kp: float
  Ki: float
  Kd: float
```

Set the PID parameters for the right wheel.

```
topic: /robot/pid/wheel/right/set
direction: (ROS -> Robot)
structure:
  Kp: float
  Ki: float
  Kd: float
```

Set the PID parameters for the position.

```
topic: /robot/pid/position/set
direction: (ROS -> Robot)
structure:
  Kp: float
  Ki: float
  Kd: float
```

Set the PID parameters for the compensation.

```
topic: /robot/pid/angle/set
direction: (ROS -> Robot)
structure:
  Kp: float
  Ki: float
  Kd: float
```
Send mouvement counter

```
topic: /robot/mouvement/done
direction: (Robot -> ROS)
structure:
data: int
```

start wiggle

```
topic: /robot/wiggle
direction: (ROS -> Robot)
structure: 
  empty
```

wiggle is done

```
topic: /robot/wiggle/done
direction: (Robot -> ROS)
structure: 
  empty
```

start crab walking

```
topic: /robot/crab
direction: (ROS -> Robot)
structure: 
  empty
```

### Services

Get the PID parameters for the left wheel.

```
topic: /robot/pid/wheel/left/get
direction: (ROS -> Robot -> ROS)
request: <empty>
answer:
  Kp: float
  Ki: float
  Kd: float
```

Get the PID parameters for the right wheel.

```
topic: /robot/pid/wheel/right/get
direction: (ROS -> Robot -> ROS)
request: <empty>
answer:
  Kp: float
  Ki: float
  Kd: float
```

Get the PID parameters for the position.

```
topic: /robot/pid/position/get
direction: (ROS -> Robot -> ROS)
request: <empty>
answer:
  Kp: float
  Ki: float
  Kd: float
```

Get the PID parameters for the compensation.

```
topic: /robot/pid/angle/get
direction: (ROS -> Robot -> ROS)
request: <empty>
answer:
  Kp: float
  Ki: float
  Kd: float
```


## Bat Signal

### Messages

Start a continuous scan.

```
topic: /batsignal/scan/start
direction: (ROS -> Bat Signal)
structure: <empty>
```

Stop scan.

```
topic: /batsignal/scan/stop
direction: (ROS -> Bat Signal)
structure: <empty>
```

Set the precision in degree.

```
topic: /batsignal/precision/set
direction: (ROS -> Bat Signal)
structure:
  precision: float
```


Set the rate in Hz.

```
topic: /batsignal/rate/set
direction: (ROS -> Bat Signal)
structure:
  rate: float
```

Send the data of the LiDAR as a 360° view.

```
topic: /batsignal/lidar/data
direction: (Bat Signal - =>ROS)
structure:
  precision: float
  data: float[]
```

### Services

Get the precision in degree.

```
topic: /batsignal/precision/get
direction: (ROS -> Bat Signal -> ROS)
request: <empty>
answer:
  precision: float
```


Get the rate in Hz.

```
topic: /batsignal/rate/get
direction: (ROS -> Bat Signal -> ROS)
request: <empty>
answer:
  rate: float
```

## GeneralPurpose

### Messages

Kill all actuators

```
topic: /end
direction: (ROS -> Robot)
structure:
   Empty
```

Set the score to be displayed

```
topic: /robot/display/set
direction: (ROS -> GeneralPurpose)
structure: <int16>
```

Set the start plate

```
topic: /robot/startPlate/set
direction: (GeneralPurpose -> ROS)
structure: <int16>
```

Send start signal

```
topic: /robot/start
direction: (GeneralPurpose -> ROS)
structure: <Empty>
```

Turn on the fan and select side to suck cherries

```
topic: /robot/fan/on
direction: (ROS -> GeneralPurpose)
structure: <int16>
```

Turn off the fan

```
topic: /robot/fan/off
direction: (ROS -> GeneralPurpose)
structure: <empty>
```

Close cherry door

```
topic: /robot/door/close
direction: (ROS -> GeneralPurpose)
structure: <empty>
```

Open cherry door

```
topic: /robot/door/open
direction: (ROS -> GeneralPurpose)
structure: <empty>
```


Start disguising

```
topic: /robot/disguise
direction: (ROS -> GeneralPurpose)
structure: <empty>
```

release disguise

```
topic: /robot/disguise/release
direction: (ROS -> GeneralPurpose)
structure: <empty>
```