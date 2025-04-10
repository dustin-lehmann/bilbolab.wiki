
> [!CAUTION] 
> Make sure that
> 1. The Raspberry Pi Compute Module has been flashed and configured (see [[Configure New Compute Module]] )
> 2. The robot's firmware and software have been installed and transferred (see [[Install Robot Firmware and Software]])
> 3. The user can connect to the robot (see [[Connect to the Robot]])

# 1 Run Setup
The robot needs to generate different configuration files to run:

| File                         | Description                                                     |
| ---------------------------- | --------------------------------------------------------------- |
| ~/robot/settings.json        | Basic settings like robot id, board revision ...                |
| ~/robot/config/board.json    | Pin and interface definitions for the used board revision       |
| ~/robot/config/hardware.json | Hardware description for installed shields, sound adapters etc. |
| ~/robot/control/default.json | Default control parameters                                      |
To simplify their generation, the user can run
```bash
python3 /home/admin/robot/software/utilities/setup.py
```

This script will try to retrieve the necessary information from `~/robot/settings.json`. If this file is not present or the user wants to configure a different setup, then the script will guide the user through the process. The user needs to set the following information:

| Data            | Description                                                    | Possible Values             |
| --------------- | -------------------------------------------------------------- | --------------------------- |
| Board Revision  | Hardware Revision of the board (see TBD)                       | `3` , `4` or `4.1`          |
| Hardware Config | Size of the robot. This is related to the three sizes from TBD | `small` , `normal` or `big` |
| Robot ID        | ID for the robot. Choose the hostname of the robot             | any string                  |


# 2 Test the Robot
> [!NOTE]
> To be added ...
