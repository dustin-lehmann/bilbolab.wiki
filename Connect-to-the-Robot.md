
There are four main ways to connect to the robot to communicate and setup the Raspberry Pi Compute Module:
# 1 Connect via Wi-Fi (External Router)
1. Setup an external router to setup a Wi-Fi network with the following settings

```
2.4 GHz:

SSID: bilbo_net
Password: bilbobeutlin

5.8 GHz:

SSID: bilbo_net_5g
Password: bilbobeutlin
```

The robot will connect to either of these networks. To add an additional network, use one of the other connection methods and then use
```
sudo raspi-config
```
and go to `System Options > Wireless LAN` to configure an additional Wi-Fi network.

# 2 Connect via Wi-Fi (Access Point from Host PC)
> [!NOTE] 
> To be added ...

# 3 Connect via Wi-Fi (Access Point from Robot)
> [!IMPORTANT] 
> This is only possible after the Compute Module has been configured (see  [[Configure New Compute Module]].)

> [!IMPORTANT]
>  This might not be enabled on older installs of the robot software and has to be enabled first

1. Look for the Wi-Fi network with SSID `<robot_name>_ap`
2. Login using the password `bilbobeutlin`
3. You should now be able to login using `ssh`
# 4 Connect via USB
> [!IMPORTANT] 
> This is only possible after the Compute Module has been configured (see  [[Configure New Compute Module]].)

1. WINDOWS only: Make sure to install the [RNDIS Driver](https://www.factoryforward.com/pi-zero-w-headless-setup-windows10-rndis-driver-issue-resolved/) required. On MacOS and Linux this does not need to be installed
2. Connect your PC using an USB-C cable to the control board
3. This should establish an RNDIS Ethernet connection to the robot. This can take a couple of minutes, depending on the operating system
4. You can now connect to the robot using `ssh`

# 5 Connect via UART
> [!NOTE]
> To be added ...


# 6 Additional: Provide Internet to the Robot
The robot needs internet access to install packages and download certain files needed for setup. The go-to choice for maximum flexibility is usually [[## 5.2 Use Router with Bridging Capability]]
## 6.1 Use additional Wi-Fi with Internet Access
This is straight-forward and requires the user to configure an additional Wi-Fi network as described above

## 6.2 Use Router with Bridging Capability
There are many routers that are able to connect to a Wi-Fi network while at the same time providing an access point for `bilbo_net` .

This is especially useful in an academic environment, where the router is able to connect to `eduroam` while providing the `bilbo_net` network and is able to bridge the internet access to the private network. 

>[!CAUTION] To connect to `eduroam` the router must be able to support **Protected EAP**

Tried and tested routers are

| Router                                                               | 2.4 GHz / 5.8 GHz | WIFI Version | Supports PEAP |
| -------------------------------------------------------------------- | ----------------- | ------------ | ------------- |
| [GL-Inet Flint AX-1800](https://www.gl-inet.com/products/gl-ax1800/) | both              | 6            | yes           |
| [GL-Inet Slate AX](https://www.gl-inet.com/products/gl-axt1800/)     | both              | 6            | yes           |
| [GL-Inet Shadow](https://www.gl-inet.com/products/gl-ar300m/)        | 2.4 GHz           | 5            | yes           |

## 6.3 Use Bridging
> [!NOTE] 
> To be added ...