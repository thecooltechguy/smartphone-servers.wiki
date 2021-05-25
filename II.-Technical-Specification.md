# Management Software
# Interface
This section describes the interface between the Raspberry Pi manager and the smartphone workers.

## Types of messages
| Type  | Sender -> Receiver | Frequency | Contents |
| ------------- | ------------- | ------------- | ------------- |
| A. Heartbeat  | Phones -> Raspberry Pi | Regular | Battery %, temperature, for each job: state, how long it's been running |
| B. Job delegation  | Raspberry Pi -> Phone  | As needed in response to E | Docker image, max memory/cpu, max runtime |
| C. Job acknowledgement | Phone -> Raspberry Pi | In response to B | Yes/No |
| D. Power ON/OFF | Raspberry Pi -> Smart Plugs | As needed in response to A | Turn power on or off |
| E. Job submission | User -> Raspberry Pi | As needed | Docker image, max memory/cpu, max runtime, (?) desired redundancy |

