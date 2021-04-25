## Week 5 : April 24
Overall goal: Implement and test job submission, job delegation, and job acknowledgment functionality
### Mobile team
0. Set up our workflow for the phones
1. Figure out the ut api for battery level, etc. and add it to heartbeats (with hardcoded ip)
2. Implement tasks
3. Determine if phone can accept push notifications/otherwise how to manage communications instantiated by the raspberry pi (websockets potentially)
### Task management team
1. Integrate Smart Plug code into existing server code
2. Implement sending tasks to phones
3. Implement receiving a response from one of the phones and updating the state of each phone on a local database on the Pi
4. Figure out and implement algorithms to distribute jobs based on phone states (for now it will be simple, will add more in later weeks)
### Benchmarking team a.k.a. Emmanuel
1. ...
### Integration (Jen)
1. Set up the testbench

## Week 4 : April 17 
Overall goal: Have heartbeats implemented, determine if we can run docker on ubuntu touch, pick 3-4 example applications
### Mobile team
1. Determine if Docker will work on Ubuntu Touch (or another type of container) 
2. Implement the sending of heartbeats
### Task management team
1. Implement the receiving of heartbeats 
2. Connect to the smartplugs to turn them ON/OFF
### Benchmarking team a.k.a. Emmanuel
1. Come up with a list of 4 example applications (don't need code yet, can be conceptual) 
