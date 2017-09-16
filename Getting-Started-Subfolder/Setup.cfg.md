# Setup.cfg

**In this file, you can find extend documentation on every option in the setup.cfg file.**

The setup.cfg is the first file that gets loaded on start of the P4wnP1 service.  
The Payload gets loaded directly afterwards and **has the ability to override variables defined setup.cfg** (so if some features don't behave like they should, their settings are probably getting overridden by the payload)
***
### **USB_VID**
**defines the USB-VendorID**  
Can be any 4-digit hexadecimal number, but if you want the Pi to like a certain device, you can look up VIDs by name at [pcidatabase.com](http://pcidatabase.com/).  
_Note:_ Mac OS only plug'n'plays Apple accessories. So you should change the VID to `0x05ac` if you plan on using the P4wnP1 only Apple devices.
### **USB_PID**
**defines the USB-ProductID**  
Can be any 4-digit hexadecimal number.  

***
### **USE_ECM**
**defines if the Pi should act as ethernet adapter on Mac OS / Linux machines**  
can be either true or false
### **USE_RNDIS**
**defines if the Pi should act as ethernet adapter on Windows machines**  
can be either true or false  
_Note:_ Since P4wnP1 is limited to USB 2.0 speeds, the reported internet speed is only 450 Mbit/s max.
You can use [this](https://github.com/mame82/ratepatch#bitrate-patch-for-p4wnp1) kernel Patch to maximize reported Internet speeds to 20Gbit/s (RNDIS) and 4Gbit/s (ECM)
### **USE_HID**
**defines if the Pi should act as keyboard.**  
can be either true or false; can be used in combination with USE_HID_MOUSE.
### **USE_HID_MOUSE**
**defines if the Pi should act as mouse.**  
can be either true or false; can be used in combination with USE_HID.
### **USE_RAWHID**
**defines if the covert HID channel is enabled.**
Used for bidirectional communication between P4wnP1 and Backdoor-Agent.
### **USE_RAWHID_FULLDUPLEX**
_Deprecated_
### **USE_UMS**
**defines if the pi should act as a mass storage unit**  
can be either true or false  
_Note:_ currently only 128MB capacity.

***
### **IF_IP**
**defines the local IP of the P4wnP1 which can be used to connect to it from the target machine.**
### **IF_MASK**
**defines the netmask**
### **IF_DHCP_RANGE**
**defines the range of possible IPs assignable to the target**

### **ROUTE_SPOOF**
**defines the traffic from the target should be routed through P4wnP1**  
_Note:_ P4wnP1 needs internet connectivity and ipv4-forwarding enabled so requests go through.

### **WPAD_ENTRY**
TODO

***
### **WIFI_REG**
**defines the WiFi regulatory domain**  
if this is not set to the country you are currently in, you may be using banned bands or not using bands you are allowed to use.

***
### I don't know when I be able to finish this. Feel free to add further documentation
