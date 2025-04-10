# 1 General
There are two main ways to use the testbed/robots:

1. Use the robot in `standalone` mode: This allows the user to use the robot without the use of a host PC and a Wi-Fi network. The robot can be used in a `demo` mode used for exhibition with a joystick or with Python scripts executed on the robot through an `ssh` connection from a different device
2. Use the testbed from a host pc in `host` mode. This allows the user to connect multiple robots at the same time, monitor and control the robots and run experiments. This can either be used in pre-existing applications that allow the control of the robots and running trajectory-based experiments or by using the Python API to implement own control or experiments.

Both modes offer different ways of interfacing with the robot.

# 2 Standalone Mode

There are two main ways to use the robot in `standalone` mode without the need for an active robot manager running on a host PC. 

### Demo Mode
The `demo` mode can be entered without the use of any host PC. The robot can be controlled by using a joystick. See [[Interfaces]] for a list of tested joysticks and how to connect them to the robot.
> [!NOTE]
> In the current version of the robot software (10.04.25, Version 2.5) the automatic pairing mode using the robot's side buttons on supported hardware only support the SN30 line of joysticks from 8BitDo  

#### Prerequisites
1. The robot has the newest firmware and hardware and is turned on
2. A compatible joystick is either paired to the robot or will be paired in the next step (see [[Interfaces#1.1.3 Connect using robot side buttons (only on supported hardware)|here]])

#### Turning the Robot on and pairing the Joystick
1. Turn on the robot
2. Wait for the side display to display the hostname and the Wi-Fi information
3. Turn on the Joystick in the compatible mode (see [[Interfaces#1.1.3 Connect using robot side buttons (only on supported hardware)|here]]).
>[!NOTE]
>For 8BitDo joysticks: Press `Start` + `X`. The joystick will turn on and blink. It vibrates when it connects to a device
4. The `side button 1` (see [[Hardware]]) will light up if a joystick is connected. If the robot features sound, it will say *"Joystick connected"*.
5. If no joystick is connected, pair the joystick either using `bluetoothctl` or by double clicking `side button 1`. When clicking the `side button 1`, the screen should display *"Search Joystick..."*. Enable pairing mode on the joystick
>[!NOTE]
>On 8BitDo controllers, the pairing button is usually located on the back, next to the USB-C port.
6. Then the joystick is connected, it will state this on the display. If sound is enabled, the robot will say *"Joystick connected"*
#### Start the Demo Mode
1. To start the `demo` mode, long-press the `side button 1`. This will start the `standalone.py` script from
```bash
robot/applications/standalone/standalone.py
```
2. The joystick can now be used according to the diagram in [[Interfaces]]

#### End the Demo Mode
To end the demo mode, either turn off the robot or long-press `side button 1` 
# 3 Host Mode
## 3.1 Prerequisites
To use the host software, ensure the following things:

1. Install Python > 3.12 with TKInter support
2. Checkout the repository. The host software is located in

```bash
testbed/software/RobotManager
```

3. Under Windows, it might be necessary to allow TCP port 6666 in the Windows firewall settings. Also if other firewalls are installed, make sure open the port as well for the use in private networks.
4. To use the Web-UI install [NodeJS](https://nodejs.org/en/download)
5. Install the Python packages listed in 

```bash
testbed/software/RobotManager/requirements.txt
```

## 3.2 Software Structure

> [!NOTE]
> To be added ...
## 3.3 Standard Application

The basic application to run to control the robots and perform basic tasks is located in the `RobotManager` under

```bash
.../RobotManager/applications/BILBO/bilbo_application.py
```

To run this, use 

```bash
python3 ./applications/BILBO/bilbo_application.py
```

#### Run CLI GUI
For easier interaction with the testbed run
```bash
python3 start_cli_gui.py
```
from a terminal while the `bilbo_application` is running. This will open up a simple CLI GUI in the terminal (see [[CLI GUI]])

#### Connect Joysticks
To interact with the robots using joysticks, pair one or more joysticks to the host PC (see [[Interfaces]])

To see a list of connected joysticks in the CLI GUI, type
```bash
. joysticks list
```

#### Connect Robots
To connect robots to the host application, you can either do

1. Start the robot over `ssh`:
	1. Turn on the robot and make sure it is in the same Wi-Fi as the host PC
	2. Login to the robot via `ssh`
	3. Run `python3 ~/robot/software/main.py`
	4. The robot should start and should connect to the host application. This will be visible in the terminal or in the CLI GUI
2. Start all robots automatically via the `robot scanner`:
	TBD

#### Control Robots via Joysticks
To assign a joystick to a robot, follow these steps

1. Make sure a joystick is connected the robot that should be controlled is connected to the host
> [!NOTE]
> You can check the connected robots by typing `. robots list` in the CLI GUI

2. You can assign a joystick to the robot using the `assign` command in the `joystick` set.
3. Navigate to the `joystick` set in the CLI GUI by
```bash
. joysticks
```
4. Assign joystick <joystick_id> to robot <robot_id> by
```bash
assign -i <joystick_id> -r <robot_id>
```
Note that <joystick_id> is a number (typically in the range 0-9) and <robot_id> is the name of the robot (typically `bilboX` with `X` being a number)
5.  The joystick can now be used according to the diagram in [[Interfaces]]
6. You can un-assign a joystick using the `unassign` command in the `joysticks` set

#### Run Experiments or develop custom Software
> [!NOTE]
> To be added ...

