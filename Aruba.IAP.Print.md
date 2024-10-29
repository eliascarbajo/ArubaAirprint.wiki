Testing printer service between wifi device and wired printer on different vlans, using Aruba Instant AP.
Printer is emulated using Raspberry Pi. 

# Devices:
- Aruba AP-345.
- Switch-Router Cisco Catalyst WS-C3560CG-8PC
- Virtual printer on Raspberry Pi 3B.
- Windows 11 laptop.

# Config:

- Switch-router:
       Level 3 interfaces:
           vlan 2:  10.2.2.1/24.
           vlan 3: 10.3.3.1/24.

        Port 1: mode access vlan 3 , connected to Rpi.
        Port 2: mode trunk , vlans 2 and 3 ,  connected to AP.

- Aruba AP-345:   SSID "TestArubaPrint" mapped to vlan 2.

- Rpi: vlan 3 ,  10.3.3.2.

In Aruba AP  isn't necessary to define the wired vlan 3 ,  it's enough to configure on the Catalyst this vlan 3 as allowed on the trunk port.

![image](https://github.com/user-attachments/assets/6f51e930-7e37-4510-893f-548e952f2c59)
