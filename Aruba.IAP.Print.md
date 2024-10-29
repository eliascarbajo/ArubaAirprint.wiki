 
Testing printer service between wifi device and wired printer on different vlans, using Aruba Instant AP.
Printer is emulated using Raspberry Pi. 

# Devices:
- Aruba AP-345.
- Switch-Router Cisco Catalyst WS-C3560CG-8PC
- Virtual printer on Raspberry Pi 3B.
- Windows 11 laptop.

# Config:

- Switch-router:

  - Interface vlan2: 10.2.2.1/24.
  - Interface vlan3: 10.3.3.1/24.
  - Port 1: mode access vlan 3 , connected to Rpi.
  - Port 2: mode trunk , vlans 2 and 3 ,  connected to AP.


- Aruba AP-345:   SSID "TestArubaPrint" mapped to vlan 2.

- Rpi: vlan 3 ,  10.3.3.2.

On Aruba AP  isn't necessary to define the wired vlan 3 ,  it's enough to configure on the Catalyst this vlan 3 as allowed on the trunk port.

# 1. Activating printer on Rpi.
Services Avahi for discovery using mDNS and service CUPS for printing are installed by default on raspbian. 
First,  install the virtual PDF printer:
- sudo apt install cups-pdf

Then, accessing to CUPS admin  (  TCP port 631 ),  activate "allow printing from internet" and "allow remote admin". 

![image](https://github.com/user-attachments/assets/6f51e930-7e37-4510-893f-548e952f2c59)

Add the printer  "CUPS-PDF (Virtual PDF Printer)" 

![image](https://github.com/user-attachments/assets/9cb9f8c8-f8c5-4387-85ed-c93e171ba303)

Mark "share this printer"

![image](https://github.com/user-attachments/assets/3d896104-0ecd-4a7f-a8b8-83d0743c8b92)

Select "Generic"

![image](https://github.com/user-attachments/assets/fbf8e43e-807a-4635-9861-ba4e11f6f5b1)


Then "Generic CUPS-PDF Printer (w/ options) (en)

![image](https://github.com/user-attachments/assets/9783803d-b08a-458b-a336-f8b5fb2fec10)


After that,  we can see mDNS announcements using Wireshark.

![image](https://github.com/user-attachments/assets/575b2f17-4692-4d83-a476-0c9e0e1a34b0)


