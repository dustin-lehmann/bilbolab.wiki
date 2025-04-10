# 1 Joysticks
Joysticks can be used to control the robot, apply and change settings run experiments. Joysticks can be used either in `host' managed mode connected to the host PC or in `standalone` mode connected to the robot itself (see [[Use the BILBO Robots]])

In general all different kinds of joysticks can be used. When connected to the host, almost all Bluetooth or USB joysticks work, whereas when connected to the robot, only Bluetooth joysticks can be used.

In the Software different mappings for usual types of joysticks are provided, but also unknown joysticks can be used by simple numbering of the buttons and axes.

The following joysticks have been tested and implemented in the software with mapping files

| Joystick                                                                    | Manufacturer | Notes                                                                                                                                          |
| --------------------------------------------------------------------------- | ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| [SN30 Pro](https://www.8bitdo.com/sn30-pro-g-classic-or-sn30-pro-sn/)       | 8BitDo       | Start with `Start` + `X` to set the controller into XBOX mode                                                                                  |
| SN30 Pro Plus                                                               | 8BitDo       | Start with `Start` + `X` to set the controller into XBOX mode                                                                                  |
| [Lite 2](https://www.8bitdo.com/lite2/)                                     | 8BitDo       | Start with `Start` + `X` to set the controller into XBOX mode                                                                                  |
| XBOX Wireless Controller                                                    | Microsoft    |                                                                                                                                                |
| [Ultimate Bluetooth](https://www.8bitdo.com/ultimate-bluetooth-controller/) | 8BitDo       | Weird stick drift with PyGame. Not recommended                                                                                                 |
| [G8 Plus](https://gamesir.com/products/g8plus-bluetooth-mobile-controller)  | GameSir      | Mobile Controller for the use with a phone. Rumble is not working under MacOS.<br><br>Start with `Reverse D Button` + `B` to start in PS4 mode |

## 1.1 Connect Joystick to Robot
To use the robot in `standalone` mode (see TBD), a joystick can be connected to control the robot's inputs and set the control modes. There are 4 ways to connect a Bluetooth Controller

### 1.1.1 Connect via `bluetoothctl`

To connect a joystick via `bluetoothctl` follow these steps:

1. Connect to the robot via `ssh` 
2. Start bluetoothctl with
```bash
bluetoothctl
```
3. Enable the agent with
```bash
agent on
```
4. (Optional): List and remove previously connected joysticks. Call `remove` for each connected joystick
```bash
paired-devices
remove <ADDRESS>
```
5. Start scanning
```bash
scan on
```
6. Set the joystick in `pairing` mode. For 8BitDo joysticks put them into XBOX mode with `Start + X` and press the pairing button
7. Pair the joystick with
```scan
pair <ADDRESS>
```
8. Trust the joystick
```bash
trust <ADDRESS>
```
9. Connect the joysticks
```bash
connect <ADDRESS>
```

The joystick will reconnect every time the robot is rebooted and the joystick is turned on in the correct mode. However, if the joystick has been connected to a different device, it has to be reconnected to the robot.
### 1.1.2 Connect using python script
> [!NOTE]
>  To be added ...
### 1.1.3 Connect using robot side buttons (only on supported hardware)
> [!NOTE] 
> To be added ...
### 1.1.4 Connect using robot app
> [!NOTE] 
> To be added ...

# 2 Host CLI
> [!NOTE] 
> To be added ...


# 3 NodeJS GUI
> [!NOTE] 
> To be added ...


# 4 Hosted App / PWA
> [!NOTE] 
> To be added ...
