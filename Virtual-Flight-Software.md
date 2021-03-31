## Milestone 1: Virtual Flight Software
While this is the first milestone, this is probably also the largest. The goal is to get standing on our own two legs with the software such that a basic control system can be run across the flight code and the simulator environment. It will require a smart architecture to allow the same core flight software to run on both the PC and the embedded platform in the same way. Once this goal of getting these two environments exchanging data in a meaningful way has been achieved, the next milestone can begin planning. 


## Core Simulation Features
### Flight Software
The flight software will execute on the embedded target and performs the primary control of the system, determining when and how to influence the control variables to drive the system to a desired state. While a complex embedded system is comprised of a lot of things, most are tertiary to this core functionality. At its base level, the system needs to do a few things:

* Gather information about the environment (sensors)
* Convert the sensor input into an estimation of the system state
* Based on the estimation, determine how far away the system is from the desired state
* Use the system error to create a signal for the control variables

### Physics Model
The physics model will be used to generate a virtual quadrotor such that software in the loop control system development is possible. It understands the system completely and is a summation of all the complex interactions seen in the real world. 

* Inputs are control signals from the flight software and user set-points
* Outputs are sensor readings
    * Acceleration
    * Rotation
    * GPS
* Must be able to inject noise, model wind gusts, simulate vibration, create system control latency, etc. 

## Software Engineering Considerations
### Data Flow
While a big question in simulation is how to accurately model the environment, another big question is how to pipe all the data around in a generic way such that the transition from "works on my PC" to "works on the hardware" is as seamless as possible? As it is with most things in software engineering, my approach is to introduce a layer of abstraction. Each primary IO path will have a dedicated resource for transmitting and receiving data. At the moment, the idea is to route this through ZeroMQ on the PC and then through standard hardware drivers in the embedded environment. The API will be written with a data first focus rather than how it actually is acquired in the real world. This should lead to software that asks the question "may I have the latest IMU readings in this structure please" instead of "ask SPI driver #2 to format a command to the MPU9060 with data format X". While nice to have that level of commonality between the sim/embedded software, that's just noise at that point.

#### Related Issues
[#1 - Create/Integrate System Data Repository](https://github.com/brandonbraun653/Valkyrie/issues/1)  
[#2 - Create Abstract HW Driver Interface](https://github.com/brandonbraun653/Valkyrie/issues/2)

### Real-Time Execution
One issue I have a feeling will come up is the issue of time. Most control systems will change their behavior based on the range of time over which they are applied. There needs to be some way to sync the simulation with the execution of the control system. A non-linear control algorithm make work great at fast speeds in the PC, but perhaps the hardware can't keep up and the approach breaks apart in the real world. 
