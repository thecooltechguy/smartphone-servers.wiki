### Overview
<img align="left" src="https://github.com/thecooltechguy/smartphone-servers/blob/main/reports/images/sys_diagram.png" alt="system diagram" width="400"> 


### Interface Specification
This section describes the interface between the Raspberry Pi manager and the smartphone workers.

| Type  | Sender -> Receiver | Frequency | Contents |
| ------------- | ------------- | ------------- | ------------- |
| A. Heartbeat  | Phones -> Raspberry Pi | Regular | Battery %, temperature, for each job: state, how long it's been running |
| B. Job delegation  | Raspberry Pi -> Phone  | As needed in response to E | Docker image, max memory/cpu, max runtime |
| C. Job acknowledgement | Phone -> Raspberry Pi | In response to B | Yes/No |
| D. Power ON/OFF | Raspberry Pi -> Smart Plugs | As needed in response to A | Turn power on or off |
| E. Job submission | User -> Raspberry Pi | As needed | Docker image, max memory/cpu, max runtime, (?) desired redundancy |

### Implementation
There are two major components to our implementation: The management software, which is implemented on a Raspberry Pi, and the worker software, which is implemented on the cell phones.

**Hardware:** We are using the following hardware: (1) For the manager, the Raspberry Pi 4 Model B with 8GB of RAM; (2) For the workers, three used Google Nexus 4 phones; (3) and for the smart plugs, the Wyze Indoor Smart Plug. 
** Software: ** Jobs are submitted to the Raspberry Pi as links to Github repos. The Raspberry Pi management software, which is implemented as a Python module running on Raspbian, is responsible for disseminating these links to the workers (the phones). 

Since the phones are running a version of Ubuntu, we are able to implement the worker software in Python, and invoke it via a bash script. When one of the phones wishes to instantiate a job, it uses the link provided by the manager to pull the appropriate Git repo, and then executes the program hosted on that repo according to the job specifications provided.

The Raspberry Pi communicates with the smart plugs via the If This, Then That (IFTTT) platform, and with the phones directly over WiFi. All communication is via the manager; the phones do not talk to each other, or to the smart plugs. We assume the presence of a WiFi network in the deployment area. 

