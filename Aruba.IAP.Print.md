 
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
<br />
<br />
![image](https://github.com/user-attachments/assets/6f51e930-7e37-4510-893f-548e952f2c59)
<br />
<br />
- Add the printer  "CUPS-PDF (Virtual PDF Printer)"  
<br />
<br />
![image](https://github.com/user-attachments/assets/9cb9f8c8-f8c5-4387-85ed-c93e171ba303)
<br />
<br />
- Mark "share this printer"  
<br />
<br />
![image](https://github.com/user-attachments/assets/3d896104-0ecd-4a7f-a8b8-83d0743c8b92)
<br />
<br />
- Select "Generic"  
<br />
<br />
![image](https://github.com/user-attachments/assets/fbf8e43e-807a-4635-9861-ba4e11f6f5b1)
<br />
<br />
- Then "Generic CUPS-PDF Printer (w/ options) (en)  
<br />
<br />
![image](https://github.com/user-attachments/assets/9783803d-b08a-458b-a336-f8b5fb2fec10)
<br />
<br />
- After that,  we can see mDNS announcements using Wireshark.  
<br />
<br />
![image](https://github.com/user-attachments/assets/575b2f17-4692-4d83-a476-0c9e0e1a34b0)
<br />
<br />

# 2. Configuring Aruba AP.
Activate "Enable Bonjour"  and  "airprint" service.

After that,  could be neccesary to restart Rpi or execute on Rpi "sudo systemctl restart cups"
<br />
<br />
![image](https://github.com/user-attachments/assets/a47d445e-281b-4277-9fb3-2407140d344a)

# 3. Add the printer on Windows PC.

After adding the printer,  wait about 1 minute  (connecting ... installing ... ready )  
<br />
<br />
![image](https://github.com/user-attachments/assets/150ec8dc-a4a9-4e52-b9d0-c76593893cae)
<br />
<br />
Then we can print a file, or a test page.  

![image](https://github.com/user-attachments/assets/d6ac0216-b108-41f3-9070-2eb24e2a3e27)


# 3. Results.

On Rpi we can see the printer documents:

`pi@pi:~ $ ls /var/spool/cups-pdf/ANONYMOUS/`

`P_303_241gina_de_prueba__ng_non-Linux-generated_files-job_1.pdf`

`P_303_241gina_de_prueba__ng_non-Linux-generated_files-job_2.pdf`

`P_303_241gina_de_prueba__ng_non-Linux-generated_files-job_3.pdf`  
<br />
<br />

These CLI commands on Aruba shows the server and user:


`48:4a:e9:c1:52:2a# show airgroup servers`

`AirGroup Servers`

`----------------`

`MAC                IP        Type  Host Name  Service   VLAN  Wired/Wireless  Role  Group  Name  AP-Name`

`---                --        ----  ---------  -------   ----  --------------  ----  -----  ----  -------`

`b8:27:eb:1b:72:58  10.3.3.2  mDNS  pi         airprint  3     wired                              48:4a:e9:c1:52:2a`  




`48:4a:e9:c1:52:2a# show airgroup users`
<br />
<br />
`AirGroup Users`

`--------------`

`MAC                IP        Type  Host Name        VLAN  Wired/Wireless  Role       Group  Name             AP-Name`

`---                --        ----  ---------        ----  --------------  ----       -----  ----             -------`

`84:7b:57:91:b8:56  10.2.2.3  mDNS  DESKTOP-9ENRF3B  1     wireless        testAruba         DESKTOP-9ENRF3B  48:4a:e9:c1:52:2a`

