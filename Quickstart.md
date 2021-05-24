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

Be sure to follow the instructions in ***TODO: Link to wiki page describing how to setup a phone for this project*** to ensure that the phone is properly setup before it is registered with the Pi server. This would also involve setting up a Wyze smart plug for this device, which you can learn more about [[here|Wyze Plug Setup]].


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