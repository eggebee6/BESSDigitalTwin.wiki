## Cyber-Physical Digital Twins
Cyber-physical digital twins are a framework for designing **autonomous**, **secure**, and **decentralized** control of a cyber-physical system.  Cyber-physical digital twins are the bridge between the real world and the cyber realm.  A digital twin does four main things:
* Interacts with the real world
* Digitally models the real world
* Thinks for itself
* Talks to others

![DigitalTwin](https://user-images.githubusercontent.com/54823750/206030301-8659904a-4962-45bf-97ef-81286e3971ca.png)

## Digital Twin Model
In this model of a cyber-physical digital twin, each of these responsibilities is delegated to its own layer.  The four layers of the digital twin model are:
* **Physical Twin** - the _physical_ part of a cyber-physical System, it interacts directly with a real-world device through sensors and actuators
* **Virtual Twin** - the _cyber_ part of a cyber-physical System, it's a virtual replica of the real-world device and is able to model the physical dynamics of the device in real-time
* **Intelligent Agent** - a model of the decision making process which interacts with and controls the Virtual Twin
* **Communications** - exchanges data with other devices, providing an easy-to-use information model and making data security a top priority

### Physical Twin
The physical twin layer directly interfaces with a physical device.  This device could be as simple as a light bulb or as complex as a three-phase AC inverter for an energy storage system.  The physical twin takes physical measurements from the device, such as electrical voltage or current, temperature, vibration, etc.  It also asserts a physical effect on the environment through the device through actions such as operating a switch or changing controller parameters.

### Virtual Twin
The virtual twin layer is a digital model of the physical device.  It uses the measurements from the physical twin as inputs to a physics-based model of the device.  The outputs of the model can be used to predict the next state of the model, and an error vector can be calculated as the difference between the predicted measurements and actual measurements.  The virtual twin can also use the physics model to help prevent the device from being placed in an invalid or dangerous state.

### Intelligent Agent
The intelligent agent is a model of the decision making process which interacts with the virtual twin.  The agent can use information from the virtual twin, such as the physical twin measurements and the error vector, to reason about the physical device.  The agent can control the physical device by issuing commands to the virtual twin.  Agent behavior can be adaptable, and improving agent behavior allows the digital twin to more proficiently interact with its environment and achieve its goals.

### Communications
The communications layer allows the digital twin to communicate with other devices.  These devices could be other digital twins, remote dashboards for human operators, or cloud-based asset monitoring services.  Data security is critically important, including the need for encryption, authentication, and integrity.  This creates a layer of trust between digital twins and other devices, allowing the digital twin to protect itself and its environment by rejecting suspicious communication.  Communication networks are subject to intermittent operation and failure (equipment damage, cyber attack, etc.), so a digital twin must be capable of operating safely and autonomously while communications are inadequate or unavailable.

[OPC UA](https://en.wikipedia.org/wiki/OPC_Unified_Architecture) is a _communication architecture_ suitable for digital twins.  OPC UA is an open source standard which takes a security-first approach to communication.  OPC UA includes a self-describing address space, allowing devices to publish values and methods which a client may access.  These values and methods could provide an up-to-date status of the physical twin or diagnostic routines available to a remote operator.
