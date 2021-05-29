Step-by-step instructions for replicating our final demo. (Video: <todo>).

## You will need
1. 3 phones set up according to the instructions in [III.](https://github.com/thecooltechguy/smartphone-servers/wiki/III.-Reproducing-our-work)
2. For each phone, a smartplug that has been registered to the phone.
3. A Raspberry Pi also set up according to [III.](https://github.com/thecooltechguy/smartphone-servers/wiki/III.-Reproducing-our-work)

## Stage 1: Set Up
1. Connect the phones to a laptop via USB (use a USB splitter if need be).
2. Plug in the Raspberry Pi and connect a monitor and keyboard.

## Stage 1: Demo
1. [Server] Start the backend API server
```shell script
cd pi_server/
python app.py
```
2. [Phones] Run this in the terminal of each phone to register it
```shell script
cd phones/
python send_heartbeat.py &
```
3. [Phone] On each phone, start a real-time communication channel between the phone and the server
```shell script
cd phones/
python client.py
```
4. Submit Task 1
```shell script
cd tests/
python test_send_task.py https://github.com/jfswitzer/knn
```
5. Submit Task 2
```shell script
cd tests/
python test_send_task.py https://github.com/jfswitzer/prime_numbers
```
6. Turn off the WiFi connection of one of the phones that is currently running a task, show that it is resubmitted to the third phone.
7. Show that the results are returned to the Raspberry Pi.
## Stage 2: Set Up
1. Connect one of the phones to power with its ssociated smartplug (make sure to mark the phones and smartplugs so that you remember which one is associated with which).
## Stage 2: Demo
1. [Server] Start the backend API server
```shell script
cd pi_server/
python app.py
```
2. [Phones] Run this in the terminal of each phone to register it
```shell script
cd phones/
python send_heartbeat.py &
```
3. Let the phone discharge below 20%, triggering a power on event.
4. Let the phone discharge above 80%, triggering a power off event.