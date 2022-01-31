# Journal Summary
In this lab WireShark was used to observe ARP broadcasts between hosts on a LAN and identify what the different responses meant.
# Find the ARP broadcast that your computer used to find the gateway's MAC address.
SUBMIT: What is the source MAC address? What is the destination MAC address?
- The source MAC address is 00:50:56:b3:c6:7d (my system)
- The destination Mac address is ff:ff:ff:ff:ff:ff (the broadcast)
 
# Now find the ARP reply from the gateways back to your computer.
SUBMIT: What is the source MAC address of this packet? What is the destination MAC address?
- The source MAC address of this packet is 00:50:56:b3:f1:2d
- The destination MAC address is 00:50:56:b3:c6:7d
 
SUBMIT: What is the "message" sent in the ARP Request?  What is the message sent in the ARP Reply?
- The message sent in the ARP Request reads, “Who has 10.0.17.2? Tell 10.0.17.59”
- The message sent in the ARP Reply reads, “10.0.17.2 is at 00:50:56:b3:f1:2d”
 
# Locate the ARP request and reply packets for this ping.  
SUBMIT What IP is ARP asking about this time? Can you explain why it wants the MAC of this IP and not 8.8.8.8?
- This time ARP is asking about who has 10.0.17.2, which is my default gateway, and then asking who has 10.0.17.59, which is the IP address of my system. I am assuming that it is asking for the MAC addresses of these IP addresses as opposed to the one for 8.8.8.8 because now that the ARP cache has been cleared, the system needs to regather this information. Without knowing the MAC addresses of the default gateway or this system, the response ping would not know what system to return to? I’m not sure if this is correct but it is the scenario that makes the most sense in my head.

# Special Items To Include In Your Tech Journal
How do you clear the ARP cache on Linux?
- You can clear the ARP cache on Linux by running the command "sudo ip neigh flush all" in the command terminal.
What filter can you use to view ARP packets in your capture?
- You can use the "arp" filter to view ARP packets in your WireShark capture.
 
