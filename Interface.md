This page describes the interface between the Raspberry Pi manager and the smartphone workers.

## Types of messages
| Type  | Sender -> Receiver | Frequency | Contents |
| ------------- | ------------- | ------------- | ------------- |
| A. Heartbeat  | Phones -> Raspberry Pi | Regular | Battery %, temperature, for each job: state, how long it's been running |
| ------------- | ------------- | ------------- | ------------- |
| B. Job delegation  | Raspberry Pi -> Phone  | As needed | Docker image |
| ------------- | ------------- | ------------- | ------------- |
| C. Job acknowledgement | Phone -> Raspberry Pi | In response to B | Yes/No |
| ------------- | ------------- | ------------- | ------------- |