# Movement detector
## Introduction

This is project which aims to create movement detector system using Raspberry Pi 3Bs with Dragino LoRa modules and cameras. It works in master-slave configuration, with many slaves and one master. General idea is about creating system, which would be able to detect movement (slave) and inform master Raspberry about it. Some action takes place after detection, our ideas: send email/sms/photo on trigger.

Such system would be useful in large area places, where WiFi is not available.

## How to use it
 
### Motion detectors

0. Enter the `lora_app` directory and run the setup script: `./setup.sh`
1. Activate the virtual environment: `source ./venv/bin/activate`
2. Run the Lora socket in the background (for example: `python3 lora_app/pySX127x/socket_transceiver.py &`)
3. Start the motion detection script: `python3 lora_app/pySX127x/motion_detection.py`

### Master receiver
TODO

## Important websites
https://wiki1.dragino.com/index.php?title=Lora/GPS_HAT
https://pypi.org/project/pyLoRa/
https://circuitdigest.com/microcontroller-projects/raspberry-pi-with-lora-peer-to-peer-communication-with-arduino
https://pypi.org/project/LoRaRF/
https://www.dragino.com/downloads/downloads/LoRa-GPS-HAT/LoRa_GPS_HAT_UserManual_v1.0.pdf