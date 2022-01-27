# Lab Summary
Using a Xubuntu virtual machine, Wireshark along with the ping command was used to determine the MAC addresses of specific systems.
# I. Observe a simple capture - Ping the Default Gateway
- Record: Include the default gateway IP in your submission
  - 10.0.17.2
- Click on the ICMP Ping Request packet
  - Record: What are the source and destination MAC addresses?
    - Source:
      - 00:50:56:b3:c6:7d
    - Destination:
      - 00:50:56:b3:f1:2d
- Click on the ICMP Ping Response packet
  - Record: What are the source and destination MAC addresses?
    - Source:
      - 00:50:56:b3:f1:2d
    - Destination
      - 00:50:56:b3:c6:7d
- Answer Question: 
  - What is the MAC address of your workstation's NIC?
    - 00:50:56:b3:c6:7d
  - What is the MAC address of the Default Gateway Router interface (NIC)?
    - 00:50:56:b3:f1:2d
# II. Observe a simple capture - Ping your other LAN  IP addresses
- Record: What are the source and destination MAC addresses?
  - Source:
    - 00:50:56:b3:c6:7d
  - Destination:
    - 00:50:56:b3:f1:2d
- Answer Question:  What appears to be the MAC address of the Instructor's PC?
  - It appears that the MAC address of the instructor's PC is 00:50:56:b3:f1:2d, which also happens to be the MAC address of our default gateway. I am assuming that the instructor in question is also running a virtual machine off of the same network that I currently am. Because both VM’s are both being hosted on the same network, they both share that network's MAC address, hence why the MAC addresses are identical. Although given that it is the default gateway that shares the same MAC address and not my virtual machine itself, I’m not sure if this explanation would make sense or not.
# Special Items To Include In Your Tech Journal
- How did you find the Ethernet interface to use for Wireshark?
  - I found the Ethernet interface to use for Wireshark by opening the Connection Information menu in Xubuntu and finding the Default Route.
- Did you use any filters to find your ping packets?
  - I used the "icmp" filter to help find ping packets in Wireshark.
- Where did you find the MAC addresses within the network packets?
  - I found the MAC addresses within the network packets by clicking on the packet in question, expanding the Ethernet II, etc... dropdown, and recording the MAC addresses listed in the Source and Destination fields.
- Include any other commands you used, issues you encountered, and troubleshooting steps you took.
  - ping
  - ip addr show
