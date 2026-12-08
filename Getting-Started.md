# Getting Started

This guide covers how to install, configure, and run the EPICS IOC for the **Lake Shore Model 336 Temperature Controller**.

## Prerequisites

* **Hardware:** Lake Shore Model 336 accessible over Ethernet.
* **Software:** 
  * Git
  * Python 3.9+

---

## 1. Installation

Clone the repository to your local machine or IOC server (If installing on your PC, it is recommended to create a separate python environment):

```bash
git clone [https://github.com/DarioLewczyk/ls336_ioc.git](https://github.com/DarioLewczyk/ls336_ioc.git)
cd ls336_ioc
```

## 2. Configuration (LS336)

Before starting the IOC, enable and configure the Ethernet interface on the Lake Shore Model 336 front panel:

1. Connect an Ethernet cable to the rear-panel RJ-45 port.
2. On the front keypad, press **Interface**, select **Ethernet**, and press **Enter**.
3. Set the **Ethernet** interface state to **On**.
4. Select the IP configuration mode (**DHCP**, **Auto-IP**, or **Static-IP**):
   * **DHCP / Auto-IP:** Wait a few seconds for the controller to acquire an IP address automatically, then note the assigned IP shown on screen.
   * **Static-IP:** Enter your lab's **IP Address**, **Subnet Mask**, and **Gateway** using the numeric keypad, pressing **Enter** after each field.
5. Verify that a valid IP address is displayed on the Ethernet status screen. The Model 336 listens for TCP socket connections on **port `7777`**.

## 3. (Ethernet Settings on PC)

* On your PC, you will need to change your network settings to use a static IPV4 with the IP address and subnet mask of the LS336. This will ensure that you can communicate to and from the LS336. 

* To test this, you can open a terminal window and ping the LS226 using the IP address shown on the front panel. 