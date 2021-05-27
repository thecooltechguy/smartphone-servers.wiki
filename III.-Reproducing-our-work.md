# Quickstart 
## Requirements
- Raspberry Pi
- A compatible phone running Ubuntu Touch (with terminal access)
- A Wyze smart plug

## [Server] Install python dependencies
```shell script
cd pi_server/
pip install -r requirements.txt
```

## [Server] Create the database
**Note:** Only the first time the server is run on a new Pi
```shell script
cd pi_server/
python create_db.py
```
After running this command, a `database.db` file should be created in the current folder (`pi_server`).

## [Server] Start the backend API server
```shell script
cd pi_server/
python app.py
```

## MVP workflow
### [Phone] Register a new device
```shell script
cd phones/
python send_heartbeat.py &
```

This script will register a new device with the server and will send heartbeat to the server every 5 seconds in the background. This script should be run from the phone. The Pi server uses device heartbeats to keep track of the phones that are still healthy and operational. Be sure to inspect this `send_heartbeat.py` file to learn more about the logic behind the periodic heartbeat process.

Be sure to follow the instructions [here](#developing-on-ubuntu-touch) to ensure that the phone is properly setup before it is registered with the Pi server. This would also involve setting up a Wyze smart plug for this device, which you can learn more about [here](#how-to-setup-wyze-smart-plugs).


### [Phone] Start a real-time communication channel between the phone and the server
```shell script
cd phones/
python client.py
```
This script will register this device with the server (if it has not been registered already) and will open a real-time socket communication with the server. This script should be run from the phone.

### Submit a new task
```shell script
cd tests/
python test_send_task.py
```

This script will submit a new task (with the job's code URL being `https://github.com/jfswitzer/ut_test.git`) to the Pi server.
Once this is done, go back to the terminal running the `client.py` script process.
You should see this "device" receive the job, work on it (for ~5 secs), and then update the server saying that the job has finished.

Be sure to checkout the `client.py` file's code to see the actual code/requests logic for receiving jobs and sending updates on the jobs (such as when they succeed/fail, etc.)

### View jobs and devices
At any point in this workflow, you can always view all devices and jobs registered with the Pi server using the following cURL commands:

#### Devices
```shell script
curl --location --request GET 'http://127.0.0.1:5000/devices/'
```

Example response:
```json
{
  "devices": [
    {
      "assigned_jobs": {
        "num_total": 0
      }, 
      "id": 1, 
      "last_heartbeat": "2021-05-04 00:40:19.647478", 
      "metadata": {}, 
      "smart_plug_key": "random_key", 
      "time_created": "2021-05-04 00:40:19.647330", 
      "time_updated": "2021-05-04 00:40:19.647498"
    }
  ], 
  "success": true
}
```

#### Jobs
```shell script
curl --location --request GET 'http://127.0.0.1:5000/jobs/'
```

Example response:
```json
{
  "jobs": [
    {
      "assigned_device_id": null, 
      "code_url": "https://github.com/jfswitzer/ut_test.git", 
      "id": 1, 
      "resource_requirements": {
        "cpus": -1, 
        "max_runtime_secs": -1, 
        "memory_mb": -1
      }, 
      "status": 3, 
      "num_attempts" : 1, 
      "can_be_retried" : false,
      "time_created": "2021-05-04 00:40:21.467057", 
      "time_updated": "2021-05-04 00:40:26.487776"
    }
  ], 
  "success": true
}
```
# How to setup Wyze Smart Plugs
1. Create a Wyze account and connect the smart plug to your account
2. Create a IFTTT account and connect your Wyze account to it
3. Create two IFTTT applets
    - Applet 1: If webhook with "battery_low" event, then turn on the smart plug.
    - Applet 2: If webhook with "battery_high" event, then turn off the smart plug.
4. Find your URL key: https://ifttt.com/maker_webhooks/ and click on Documentation.
5. Use your URL key to register the device through the pi_server

# Developing on Ubuntu Touch
Follow these steps to get started developing on Ubuntu Touch (UT).

### 0. General Notes and Warnings
Do not let the phone fully discharge! Otherwise it might enter a weird boot state.

These guidelines were written while developing on Google Nexus 4 phones. They might not apply to all devices.

### 1. Enable Debug Mode
[On the phone] Navigate to Settings -> About -> Developer Mode. Toggle developer mode on. Now when you connect your phone to your computer, it should be recognized.

### 2. Get set up with adb
From https://sturmflut.github.io/ubuntu/touch/2015/05/08/hacking-ubuntu-touch-part-4-developer-mode-and-ADB/

`adb start-server` \
`adb devices`

You should now see a device listed. If no devices are listed, your machine isn't recognizing the phone.

`adb get-state` 

This will prompt you to check the phone for a dialogue box. Click 'enable' on that box. 

You can now:

Open a shell on the device with:

`adb shell` 

Copy files to/from the device with:

`adb push <local source> <phone dest>` \
`adb pull <phone source> <local dest>` 

### 3. Enable R/W mode
From https://ubports.com/blog/ubports-news-1/post/terminal-chapter-3-3073 \
By default, the UT root is read-only. To enable writes: 

`sudo touch /userdata/.writable_image` \
`sudo reboot`

### 4. Repartition the drive
UT allocates very little space for systems' folders, making it difficult to install packages. To fix this, run:

https://github.com/KDE/plasma-phone-dev-setup/commit/cce4f0dfe403b871a204bf8277501d15da53cec0#diff-16640cedf7044e5f5b3474cca779801e263f250dd88bd12929dbedaf7345eb0b

### [Optional, alternative to 4] Remount apt cache
From: https://abz89.wordpress.com/2010/02/11/change-an-apt-cache-folder-location/ \
By default, the apt-get cache is located at `/var/cache/apt`, but there isn't enough space in this partition for installing packages. To fix this, reroute the cache to /tmp:

`cd /tmp` \
`mkdir apt` \
`cd apt` \
`mkdir partial` \
`sudo nano /etc/apt/apt.conf` \
Add this line (make sure to keep the semi-colon):
`dir::cache::archives /tmp/apt;` \
`sudo apt-get update` \
`sudo apt-get upgrade` 

After that it's a good idea to run `sudo apt-get autoclean && sudo apt-get autoremove` every so often to clean the cache and remove unused packages. Also periodically run `sudo rm /var/lib/upower/*dat`

### 5. Install MISC dependencies
`gcc-multilib`
`build-essential`
`python3-dev`
`git`

### Known issues
- [Resolved] If you let the phone die, it may enter a weird boot state where it just shows the google logo; if this happens, and recovery mode isn't working, you nay have to open up the back and unplug/replug the battery, then enter recovery mode. If recovery mode works, try re-flashing the operating system with the ubports installer.
- [Resolved] Sometimes the internet stops working, even though the phone says it's connected. One fix is to run `sudo service network-manager restart`
- [Unresolved] Phone restarts every so often

# Physical case
The files for 3D-printing our physical case can be found [here](https://github.com/thecooltechguy/smartphone-servers/tree/main/3dprint_files).