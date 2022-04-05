# Special Items To Include In Your Tech Journal:
What is required for devices on different VLANs to ping each other?
- In order for devices on different VLANs to ping each other you must first choose a switch to connect to the router. From there, choose an open port, and set it to Trunk. Then in the CLI tab enter config interface mode and enter the following commands:
"switchport trunk native vlan 10", followed by "switchport nonegotiate". From there, connect the router to the port on the switch that was set to Trunk, and the PCs should all be able to ping each other.