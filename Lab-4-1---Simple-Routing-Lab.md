# Q1: SUBMIT screenshots of your workstation successfully pinging the other workstations on your router
![](https://cdn.discordapp.com/attachments/398632187282325506/941364142885970017/IMG_0710.jpg)

# Q2: Answer the following questions:
What is the Source and Destination MAC address on the workstation sending the ping?
- Source
  - 2c:4d:54:f1:94:37
- Destination
  - b4:fb:e4:1e:6c:96

What is the Source and Destination MAC address on the workstation receiving the ping?
- Source
  - b4:fb:e4:1e:6c:97
- Destination
  - b0:6e:bf:2a:45:02

Why are they different?
- They are different because each port on a switch has its own MAC address. Because both workstations are connected to different ports, they will have different source/destination MAC addresses. The sending workstation will receive the MAC address if the port it’s connected to, and the receive workstation will receive the different MAC address of the port it’s connected to. You can actually see this reflected in the destination of the sending workstation and the source of the receiving workstation, where the MAC addresses are exactly the same, just incremented by one. I assume this is because the switch ports are right next to each other.

# Tech Journal Entry:
How did you connect to the edge router?
- I connected to the edge router by plugging an Ethernet cable into ETH0 on the switch, and the other end into my workstation. I then set my IP address to 192.168.1.10, the subnet mask to 255.255.255.0, and the gateway to 192.168.1.1
How did you configure the interfaces on your edge router?
- I configured the interfaces on the edge router by going to 192.168.1.1 on a web browser, logging into the Dashboard, and manually entering the correct IP Addresses for the other two workstations.


