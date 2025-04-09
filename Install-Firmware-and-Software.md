# 1 Firmware

The firmware files for the STM32H743 on the `v3`, `v4` and `v4.1` control boards can be found in the repository under
```
robots/bilbo/firmware/
```

Pre-compiled firmware can be found under
```
robots/bilbo/firmware/precompiled/...
```
Choose the following firmwares, based on the size (`<size>`) of the robot (`small` | `standard` | `big`) the type of motors (`<motors>`) installed (`<sm_can>` | `<sm_rs485>`) and the revision (`<revision>`) of the control board (`<v3>` | `<v4>` | `<v4-1>`)

If the desired firmware is not found or changes have to be made, then the firmware has to be recompiled.

> [!CAUTION]
> Do not use the `.bin` option from Cube-IDE since the linker script adds RAM content to the `.hex` file. The CubeProgrammer and the implemented functions for flashing from the Raspberry Pi discard these memory regions from the `.hex`. When directly converting to `.bin` this results in a file size of >600 MB and cannot be flashed to the STM32.
## 1.1 Compile Firmware
> [!Note] To be added ...

## 1.2 Upload Firmware

To upload the firmware there are 4 possible ways:

### 1.2.1 Upload/Debug via Cube-IDE

> [!NOTE]
> To be added ...
### 1.2.2 Upload via Cube Programmer
1. Download and install the [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html)
2. Connect the board to an ST-Link V2 or ST-Link V3 to the PC using the 10-pin SWD connector (see Image)
3. Start Cube Programmer
4. Select the ST-Link and click `connect`
5. Click `download` and choose the `.hex` or `.elf` file to upload
### 1.2.3 Upload via Robot Software
1. Ensure that the target robot is turned on and in the same Wi-Fi as the host PC or the host PC has joined the robot's access point 
2. Ensure that the robot software has been already put onto the robot
3. Put the desired firmware `.hex` file onto a known location on the robot using `rsync`, `sfp` or comparable methods
4. Login to the robot using `ssh admin@<hostname>` 
5. Execute

```bash
python3 /home/admin/robot/software/utilities/firmware_update.py <path_to_hex>
```

with `<path_to_hex>` being the `.hex` file to be flashed

Alternatively you can call `firmware_update(file)` from

```bash
/home/admin/robot/software/hadware/stm32/firmware_update.py
```

from your code to update the STM32.
### 1.2.4 Upload via Host Software
1. Ensure that the target robot is turned on and in the same Wi-Fi as the host PC or the host PC has joined the robot's access point 
2. Ensure that the robot software has been already put onto the robot
3. Locate the Host Software in the repository under `testbed/software/RobotManager`
4. Start the script with

```shell
python3 ./utilities/update_firmware.py
```

and select the `.hex` file on the host pc. It will be uploaded to the robot and flashed onto the STM32. The flashing processed is finished once a popup opens that says that the flashing has been performed successfully and the audio cues from the robot's startup have been given.

# 2 Software

The robot software is located in the repository under

```bash
robots/bilbo/software/BILBO-Software
```

To upload/update the software onto the robot there are different ways. The main three methods are shown here:

## 2.1 Upload and Debug using PyCharm

1. Download and install [PyCharm Professional](https://www.jetbrains.com/pycharm/)
> [!IMPORTANT]
> Only the `Professional` version has the `ssh` - Debugging feature. Most university emails work for a free professional license using the Intellij Education Program

2. Open the robot software folder as a PyCharm Project
3. In the Interpreter view select `Add new Interpreter > On SSH...`
4. Enter the robot's hostname under `Host`  (Note: on MACOS it might be necessary to add `.local` to the hostname)
5. Enter `admin` as Username and click `Next`
6. Enter the password (if the ssh key has not been copied to the robot)
7. Choose `System Interpreter`
8. Verify that the Interpreter has been selected as `/usr/bin/python3`
9. Under `Sync folders` choose `/home/admin/robot/software` as `Remote Path`
10. Click `Create`

Now, whenever a file is saved, it is uploaded to the remote device. Python scripts can be started and debugged directly from PyCharm.

## 2.2 Upload via Host Software

1. Ensure the `RobotManager` folder from the repository (`testbed/software/RobotManager`) is located on the host PC
2. Ensure the target robot is turned on and host PC and robot share the same Wi-Fi or the robot is connected to the PC via USB (see [[Connect to the Robot]])
3. Execute 

```bash
python3 <path_to_robot_manager>/utilities/update_software.py
```

4. The program will open up a GUI in which the user can select the folder that contains the robot's software, which will be uploaded to the compute module
5. After successful transfer the user is asked whether they want to execute `setup.py` (see [[Setup the Robot]])
## 2.3 Git Checkout and Install

> [!NOTE]
> To be added ...
## 2.4 Additional: Update Software using Internal Updater

> [!NOTE]
> To be added ...

