# Overview
In our lab, we use **RealVNC** software to remotely control the computers in our experiment rooms.
There can be a few different uses for this:
1. View and control the main computers in charge of the birdsong recordings. It could be either from home (in the next section) or from within the lab (for lazy people).
2. View and control the Raspberry Pis that are in charge of controlling the light cycle within the cages, and record weight and sensor data.

*The remote control is done by connecting to a computer's current IP (determined by the internet port it is connected to) - and it must be connected to the Weizmann network. All ports currently used should be already connected, but for adding a new one - contact Arthur the department's IT guy, and tell him the port number you want to add to the network.

# How to use RealVNC
This software is already installed in the `mac mini` computers that are in both of the experiment rooms, as well as other computers in the lab.
For instructions on how to install the software visit [this website](https://help.realvnc.com/hc/en-us/articles/360002253198-Installing-and-Removing-RealVNC-Connect) and follow the instructions ('MacOS' for mac computers, 'Ubuntu' for Raspberry Pis working on Linux). Or simply ask your LLM to assist you with that.

Once set up, the main screen should look something like this:
<img width="612" height="460" alt="image" src="https://github.com/user-attachments/assets/ebe255a8-25ba-4dc1-92c8-82767a0c573f" />

## Adding a new computer for remote control:
1. Open a terminal in the target computer
2. type ifconfig (mac) or ipconfig (linux / windows)
3. Look for the IP pattern (something like 132.77.73.xxx). It will appear right after `inet`. Some conputers will have more than one port - choose the one that best matches this pattern.
4. Go to the 



# RealVNC Remote Connection Guide  
*Neuroscience Laboratory – Internal Use*

This guide explains how to use **RealVNC** to remotely access laboratory computers over the **local network** using their **IP addresses**.

---

## Prerequisites (All Computers)

- All computers must be connected to the **same local network** (lab Ethernet or Wi-Fi).
- **RealVNC Server** installed on the **target computer** (the computer you want to control).
- **RealVNC Viewer** installed on the **master computer** (the computer you connect from).
- Valid **user credentials** for the target computer.

---

## Step 1: Find the IP Address of the Target Computer

You must know the **current local IP address** of the computer you want to access.

### Windows
1. Open **Command Prompt**
2. Run:

       ipconfig

3. Find the line labeled **IPv4 Address**  
   (example: `192.168.1.42`)

### Linux / macOS
1. Open **Terminal**
2. Run:

       ifconfig

   or:

       ip addr

3. Look for an address like `192.168.x.x` or `10.x.x.x`

⚠️ IP addresses may change after reboot — always verify before connecting.

---

## Step 2: Setup on the Target Computer (Server)

These steps are performed **on the computer you want to access remotely**.

1. Install **RealVNC Server** from https://www.realvnc.com  
2. Launch **RealVNC Server**
3. Ensure the server status is **ON / Running**
4. Open **Server Settings**:
   - Enable **VNC connections**
   - Allow connections from the **local network**
5. Ensure the system firewall allows traffic on **port 5900**
6. Verify that the user account you will log in with has permission for remote access

---

## Special Case: Using RealVNC on a Raspberry Pi

Raspberry Pi computers as configured in out lab, already come with a built-in VNC server, but we still require a few additional checks before RealVNC can be used.

### Step A: Enable RealVNC Server on the Raspberry Pi

On the Raspberry Pi (target computer):

1. Open the **Raspberry Pi menu**
2. Go to **Preferences → Raspberry Pi Configuration**
3. Open the **Interfaces** tab
4. Set **VNC** to **Enabled**
5. Click **OK**
6. Reboot the Raspberry Pi if prompted

This starts the RealVNC Server service.

---

### Step B: Confirm RealVNC Server Is Running

After reboot:

- Look for the **VNC icon** in the top-right system tray  
  OR
- Run in Terminal:

       systemctl status vncserver-x11-serviced

The service should be shown as **active (running)**.

---

### Step C: Find the Raspberry Pi IP Address

In Terminal on the Raspberry Pi, run:

       hostname -I

The IP address will look like:

       132.77.73.xxx

Use this address in RealVNC Viewer from the master computer.

---

### Step D: User Login Requirements on Raspberry Pi

The Raspberry Pis in our lab use these credentials:
username: `cohenlab`
pass: `S0ngCanar1352024!`

---

## Step 3: Setup on the Master Computer (Client)

These steps are performed **on the computer you are connecting from**.

1. Install **RealVNC Viewer** from https://www.realvnc.com  
2. Open **RealVNC Viewer**
3. Enter the target computer’s IP address:

       132.77.73.xxx

4. Press **Enter**
5. Enter the **username and password** of the target computer (for mac - usually `cohenlab` with the current password, which changes every 6 months - check with other lab members if necessary).
6. Accept the security warning if shown

* Once connected to a remote session once, you can name this specific computer for later use. 
The RealVNC desktop in out already configured computers looks like this:
<img width="612" height="460" alt="image" src="https://github.com/user-attachments/assets/5e5602d7-14cf-4a4f-a993-32be2233caf6" />

---

## Step 4: Using the Remote Session

Once connected, you will have full desktop access to the target computer and can:
- Monitor ongoing experiments
- Control acquisition or analysis software
- Perform maintenance without physical access

For best performance, use **wired Ethernet** when possible.

---

## Lab Best Practices

- Label machines with **computer name and location**
- Maintain a shared table:

       Computer Name | Typical IP | Physical Location

- Avoid rebooting acquisition computers during active experiments

---

*For static IPs or advanced network configuration, contact lab IT support.*
