# Acoustic Chambers Environment Control Guide

Welcome to the NeuralSyntaxLab !
Below is a brief guide on how we control the environmental conditions of the birds.

In our experiments, birds are housed in acoustic chambers. These chambers include wide spectrum LEDs to mimmick sun light and a fan system to circulate fresh air in the chamber. Seasonal birds, like the canaries we study, are sensitive to the daily cycle of light and dark, the photoperiod, and to its changes as days grow longer in spring and grow shorter in autumn. To mimmick this in the acoustic chambers, we created the environment control and monitoring setup described in this repository. This setup, called *environmental system* and sketched in figure 1, controls the light switch in up to 8 acoustic chambers, monitors the light level, humidity, and temperature in a sentinel chamber, and monitors the weight of up to 8 birds using [in-house built scales](https://github.com/NeuralSyntaxLab/acoustic_chamber_environment_control/blob/scale_system_yc_version/scale_system_documentation/scale_design.md).

<figure>
<img src = "https://github.com/user-attachments/assets/3f617a45-ea5e-4f6d-8036-1d348ed8e47e" width = "1000" height = "850"> <br>
<figcaption> Figure 1: The environmental system setup </figcaption>
</figure>

## Table of contents
1. Overview
2. How to access each Raspberry Pi
3. System operations:
* Controlling the light cycle
* The sensor box
* The perch-scale system

## Setup overview
In the lab, we have two experiment rooms: The `Big recording room` and the `Small recording room`. The `Big recording room` features 21 acoustic chambers, divided into three rows, each controlled by one `environmental system` (a set of Raspberry Pi + Arduino). The `Small recording room` features 12 additional acoustic chambers, divided into `The hive` section - 9 boxes in a 3 by 3 formation, and the `EPhys` (Electro-Physiology) section - 3 boxes stacked on top of each other, designated for birds involved in neuro-physiological experiments. Each of these is controlled by one `environmental system` (the first is specialized to handle the light cycle in 9 boxes instead of 8). 
Thus, we have **five** `environmental systems`, each is given its own unique name: `Top Row`, `Middle Row` and `Bottom Row` in the big room, and `The Hive` and `EPhys` in the small room. The control unit of each system is stationed on the communication rack next to the computer that controls the sound recording, from which cables are spread to each one of the acoustic chambers for light control and data acquisition. 
### The control unit
One control unit is comprised of the following items:
* **Raspberry Pi** - a minicomputer running on Linux operating system, on which we configured the [acoustic chambers environment control](https://github.com/NeuralSyntaxLab/acoustic_chamber_environment_control/tree/main) repository. This minicomputer runs a Python script that controls the light cycle and gathers data from the sensors and perch-scales according to the user's choice.
* **Arduino UNO** - a microcontroller that handles communication between the Raspberry Pi and the various electronic devices stationed in the acoustic chambers.
* **Light Cycle Control Box** - A small plastic box built for managing the electronic cables used to handle the lights in each acoustic chamber. This box easily connects to the Arduino and enables spreading the signal (to turn the lights on and off) to up to 8 different acoustic chambers using a specialized communication cable (the white cables) that connects to the light switch of each acoustic chamber and to connectors fixed to the sides of this box. 
* **The Sensor Box** - A small plastic box containing a light sensor and a DHT (temperature and humidity) sensor that acquires data each second and sends it to the Arduino using a specialized cable.
* **Perch-Scale System Control Box (Optional)** - A small plastic box built for managing the electronic cables used to gather the data from up to 8 perch-scale devices, each stationed in one acoustic chamber and wired to the control box using a specialized communication cable (the grey cables) and connectors fixed to the sides of this box. 

Further specifications on each of these components is documented in the [acoustic chambers environmental control](https://github.com/NeuralSyntaxLab/acoustic_chamber_environment_control/tree/main) repository.

## How to access each Raspberry Pi 
These minicomputers can be operated by simply connecting them to a screen, keyboard, and mouse. But since we don't want 5 screens standing in the communication rack just for that, we access each of these minicomputers remotely from the main computer in each recording room. To do that we use `RealVNC` software.

<img width="82" height="60" alt="image" src="https://github.com/user-attachments/assets/67171396-434b-472f-816b-1adfa12d0598" />

Look for this icon on the desktop and double-click on it. A menu should open:

<img width="905" height="672" alt="image" src="https://github.com/user-attachments/assets/2116c7ea-ea2b-4660-a167-4af91e5bf47d" />

This menu shows a list of computers already-configured for remote control. Find the name of the control unit you wish to open (e.g `Bottom Row Raspi`) and double-click on it.

\* The password should be inserted automatically but if its not use the username `cohenlab` and the password `S0ngCanar1352024!`.

## System Operations
All system operations are controlled by a Python script called `control_main.py` running on the Raspberry Pi minicomputer. This script:
* Determines when lights should be turned on/off according to user-defined photoperiod regimes, and sends on/off commands to the relay module switches on each acoustic chamber via the Arduino.
* Sends progress messages to the user every minute.
* Receives a sentinel chamber's temperature, humidity, and light sensor data from the Arduino and saves it locally as `.csv` files.
* Receives weight data of birds that are being monitored using the perch-scale system via the Arduino and saves it locally as a `.csv` file per bird.
* Send sensor or weight reports to the lab's Slack channel `monitor alerts` upon user-defined configurations. 

### Controlling the light cycle
The light status in each `environmental system` is handled by a *Trigger Relay Module* - a small, blue device fixed to the side of each acoustic chamber. This module overpasses the manual light switch next to it, allowing us to control the light status by sending a on/off signal. This signal is sent via the Arduino, according to the user-defined instructions embedded in the `control_main.py` script. This way, you can edit the configuration file and determine the light cycle.

The configuration file (`config_file.yaml`) enables several options for controlling the light cycle:
* By specifically defining "sunrise" and "sunset" times ('HH:MM' format) for turning the lights on and off accordingly.
* By defining a stable date, the system will fix the light cycle to the sunrise and sunset times in our location on the desired date (data taken from the `astral` and `datetime` python packages).
* Additional days/hours offset - define +/- offsets to deviate from the defined stable date and the system will fix the light cycle to that date + the defined offset. 

Making these changes to the light cycle in one environmental system requires a small adjustment to the configuration file. 
To find it:
* Access the desired control unit (Raspberry Pi).
* Close the terminal currently running `startup_script.sh`. The other terminal should be closed as well.
* Open the `acoustic_chambers_environment_control` folder on the desktop.
* Open `config_files` -> `config_file_1.yaml`
* Follow the instructions on this [guide](https://github.com/NeuralSyntaxLab/acoustic_chamber_environment_control/blob/scale_system_add/README.md#the-light-cycle-only-operation-mode). 
\* For simply changing the light cycle in an already-running setup, ignore step 1 (Load Arduino microcontroller...).
\* It is recommended to first read the [config file user manual](https://github.com/NeuralSyntaxLab/acoustic_chamber_environment_control/blob/scale_system_add/config_files/How%20to%20use%20the%20config%20file.md) for better understanding.


### General environmental control system for longitudinal experiments

Most experiments in our lab involve housing songbirds in soundproof acoustic chambers, which contain an internal lighting system that can be turned on and off using a simple light switch at the side of each box. . We also monitor the environmental conditions within the cages, such as light, temperature and humidity. Lastly, as a safety measure to monitor the well being of the birds, we have an in-house developed weighing system. All of these 

*Setting up this control system has hardware and software components:*

* Hardware components, wiring, and construction: We build a custom modular setup to control 1-8 acoustic chambers from a single Raspberry Pi that controls the system through an Arduino controller. [This document](https://github.com/NeuralSyntaxLab/acoustic_chamber_environment_control/blob/main/Acoustic%20chambers%20%20sensors%20and%20control%20hardware%20assembly.md) describes the sensors (light, humidity, temperature ..) and light switches and how to connect them to the Arduino card.
* Software components and configuration: [This repository](https://github.com/NeuralSyntaxLab/acoustic_chamber_environment_control/tree/main) contains the scripts (python and bash) that run on the Raspberry Pi, the Arduino code, and instructions for setting up and configuring the Raspberry Pi's system. The repository also includes instructions for configuring daily data backup to the lab's [stroWIS drive](https://github.com/NeuralSyntaxLab/lab-handbook/wiki/Lab-Operations-and-Procedures#storwis).

*Operating the control system:*
Once the setup is ready, the system is very simple to operate and oversee: 
* We use a simple text configuration file to set the light cycle schedule. Examples and further explanation can be found [here](https://github.com/NeuralSyntaxLab/acoustic_chamber_environment_control/blob/main/config_files/How%20to%20use%20the%20config%20file.md)

* The system sends reports via slack.
Our Python script automatically sends messages to a dedicated slack channel when the light turns on or off according to schedule. 
the message contains the time when the light was turned on or off and in which acoustic chamber 


* The system saves data
The data is saved automatically by the Python script onto a .csv file at a path chosen by the user.
once a day at 6:00, the data is transferred to a desired location on the storWis service. See [Copying data to the remote disk](https://github.com/NeuralSyntaxLab/acoustic_chamber_environment_control/tree/main#copying-data-to-the-remote-disk) 