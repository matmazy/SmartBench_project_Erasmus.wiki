# SMARTBENCH
This is wiki of the SmartBench project. There is explained everything you need to know.

<p align="center">
  <img src="https://github.com/user-attachments/assets/1e70e7e4-e155-49ec-ae00-9647a8ef9572" width="544" />
</p>

## 1. Project Overview
Smartbench is the final project for our IoT subject for this course, for which we have created an intelligent bench with an integrated **RaspberryPi** to encourage social cohesion around university campuses and social areas using the latest 4.0 technology. Having a futuristic and appealing design, our bench will be reactive  to human interaction through tools such as databases in the cloud, API interactions, and many more sensors and actuators.

## 2. Repository Structure (Final)
This is the final structure of our project, where we have stored all the previous trial files in the `old/` directory and the ones we will use in the `final/` directory. Apart from that all the files that are outside from those two directories will be complementary or the ones that will be directly executed to carry on the process.
```bash
├── bluez-alsa
├── final
│   ├── button_control.py
│   ├── influxdata-archive_compat.key
│   ├── led_weather.py
│   ├── notif_flash.py
│   ├── weather_influx.py
│   └── voice_control.py
├── grove.py
├── old
│   ├── audio_manager.py
│   ├── button.log
│   ├── buttonThingSpeak.py.viejo
│   ├── cron.log
│   ├── led.log
│   ├── light_sensor.py
│   ├── lights.py
│   ├── lightsV2.py.viejo
│   ├── trial.txt
│   ├── wake_sony.sh
│   ├── weatherleds.py
│   └── weather.log
├── __pycache__
│   └── lightsV2.cpython-313.pyc
├── README.md
├── spotify-control.sh
├── start_cli.sh
└── stop_smartbench.sh
```

## 3. Core Python Files
### 3.1 button_control.py
Role:
- Detects button presses
- Sends interaction events to ThingSpeak each 1 second interval
- Sends information output via terminal

Responsibilities:
- Read GPIO button state
- Upload data using HTTP GET requests
This file is central for usage metrics such as button presses per day.

### 3.2 led_weather.py
Role:
- Query the temperature recorded and display it in the terminal.
- Depending on the day of the week display a certain LED display. If we are on a Friday or Saturday, then display the party lights. If we are not, display colder/hotter displays depending on a threshold established for the temperature queried from the cloud DB. 

Responsibilities:
- Intermediary between the LED bar sensor and the temperature recorded. 

### 3.3 weather_influx.py
Role:
- Get the temperature information straight from a weather API. 
- Store it in the cloud DB. 

Responsibilities:
- Get the current temperature of **Bilbao** from the weather API and store it **InfluxDB**.

### 3.4 notif_flash.py
Role:
- Display the *notification lights* set up.

Responsibilities:
- When the button is pressed, it will display a flash of white lights. 

### 3.4 voice_control.py
Role:
- Microphone processes voice command, "Hicell"(red light that confirms), rigth after that, you say the net command, for example, "turn off the ligths"(while red light, you say it and a blue light should appear).

Responsibilities:
- If you asko to turn off the ligths, it should turn them off, if "turn on the lights", then, turn them on.

WARNING:
-It worked well, until we tried integrating it with the rest, the problem is that while led bar gets signal from led_weather, that will collide with the command from the speech recognizer and will not obey, we tried many times but couldn't figure it out. A shame.

## 4. Audio Integration
In order to play music from the bench, we will use the third-party repository `Raspotify`, which will be initialized when the automation is executed. This library will allow the bench to play as a playable device in *Spotify*, making it possible to choose a song to reproduce from our devices and make it sound straight from the bench. 

## 5. Data Storage & Visualization
We have managed to integrate two different services for storing and visualizing our captured data. 
### 5.1 ThingSpeak
We have used this service to store and visualize data captured when the button is pressed (1) or released (0). via a graphical representation, we have visualized an evolution of the pressing/releasing process over time that oscilates between the values of 0 and 1. 

### 5.2 InfluxDB
For the task of storing and retrieving temperature information queried from the weather API, we have used this specific cloud DB. Inside we created a *bucket* for the project and stored all the required data. Being able to visualize it in a tabular or graphical way, it is then possible to query from it using simple **SQL** queries. 

## 6. Replication Guide (Summary)
### 6.1. Prerequisites
In order to successfully setup and run the automatized bench, there are several prerequisites we must ensure we fullfill. Which would be the following:

- The bench device must be connected at all times to energy supply.
- Each sensor connected to the RaspberryPi must be connected to the corresponding port in the **Grove hat** to ensure a successfull functionality: 

Button sensor in Port D5, LED light bar in Port D18, Speech Recognizer in UART Port
- As we are going to execute the automatization process from another device which is not the **RaspberryPi** itself, we highly suggest connecting the latter via a **LAN** wire.
- Using the **SSH (Secure Shell)** protocol will be possible as long as both devices are connected to the same network, so the device to execute the automatization process from should also be connected via a **LAN** wire to the same network.
- Tools such as **Python** and **Git** already come pre-installed in the device's SD memory card.
- Have the **SSH** protocol enabled from the raspi.
  
The devide should look like the following image in order to proceed with the execution (the image shows the internal structure of the device, without its design shell):

<p align="center">
  <img src="https://github.com/user-attachments/assets/4e1f03d2-27e1-43af-88ff-b42fa0ef4d72" width="544" />
</p>

### 6.2. SSH Connection
To establish the connection between the **RaspberryPi** and our device, we will first have to get the former's **Ip Address**, with the following command executed in the raspi's terminal:
```bash
hostname -I
```
Now from the device we plan to execute everything from, we will need to execute the following order to successfully connect to the device via the **SSH** protocol from our device's terminal:
```bash
ssh admin@<the IP address obtained in the last command>
```
We might also be asked to accept the protocol establishment and introduce the raspi's password to connect. Which the password is just *admin*. After that, we should see that we are now inside the raspi and be able to access all of its containing files.

### 6.3. Start/Stop the Execution
To start and stop the automatization process, we have created a respective **bash** file for each task. We will first have to move to the directory where these files are. 

```bash
cd ~/SmartBench---Group-7/
```
(This step is not necessary if you directly clone the repository, as you will be directly sent to this working directory)

In this directory, we will have all the files that have been created in order to make the bench project functional, we have decided to keep all the files created throughout the whole project even though they are not strictly essential. The corresponding **bash** files to start and stop the process are these:
- **start_cli.sh** (For starting the process)
- **stop_smartbench.sh** (File to stop the automatizion process)
These two files contain all the necessary instructions and files needed to carry out the process, and the final scripts used to create the process are stored in the **/final** directory. Which has the following structure:

```bash
final/
├── button_control.py
├── influxdata-archive_compat.key
├── led_weather.py
├── notif_flash.py
├── weather_influx.py
└── voice_control.py
```

Finally, to start and stop the process these are the required commands to run in a terminal:
To start the process:
```bash
./start_cli.sh
```
And to finish it:
```bash
./stop_smartbench.sh
```
