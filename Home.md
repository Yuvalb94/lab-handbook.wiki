# Acoustic Chambers Environment Control Guide

Welcome to the NeuralSyntaxLab !
This guide will give you a brief of how the experiment rooms environmental conditions are managed.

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