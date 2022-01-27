# Lab Summary
Using the Windows Command Prompt, different commands were run to find out specific information relating to my computer's networking information, along with networking information for certain websites.
# Network Discovery Lab Part 1
- Fill in the following information for your Ethernet Adapter:
  - IPv4 Address:
    - 10.0.0.50
  - Subnet Mask:
    - 255.255.255.0
  - Default Gateway:
    - 10.0.0.1
  - Screencap:
    - ![](https://i.imgur.com/Vuiqekt.png)

- Run the command ipconfig /all. Fill in the following information:
  - Physical Address(of your active port):
    - 04-33-C2-B2-C4-B5
  - DNS Servers:
    - 75.75.75.75
    - 75.75.76.76
  - Screencap:
    - ![](https://i.imgur.com/XWuQ0L5.png)


- Take a Screenshot of Successful Ping to:
  - your default Default Gateway
    - ![](https://i.imgur.com/erYgQiZ.png)
  - Google.com
    - ![](https://i.imgur.com/TssivSB.png)
  - Champlain.edu
    - ![](https://i.imgur.com/yP5Fez8.png)

# Network Discovery Lab Part 2
- Run the command tracert www.google.com. How many hops were there between you and google? What are the names of the routers?
  - When I ran the above command, there were 12 hops between me and google. The two legible routers that were listed were both comcast.net
  - Screencap:
    - ![](https://i.imgur.com/7GucMru.png)

- Answer the following: (1 point) Add screen capture
  - Type www.youtube.com
    - What is the actual name of www.youtube.com?  How many IP addresses are assigned to www.youtube.com?
      - The actual name of www.youtube.com is "youtube-ui.l.google.com
      - There are 20 IP addresses assigned to the website.
    - Take a screenshot of the cmd window and paste it below.
      - ![](https://i.imgur.com/Xo9QxCG.png)
  - Type www.champlain.edu. 
    - What is the actual name for www.champlain.edu? How many IP addresses are assigned to champlain.edu?
      - It appears that the actual name for www.champlain.edu is in fact just www.champlain.edu.
      - There is 1 IP address that is listed as being assigned to www.champlain.edu
  - Take a screenshot of the cmd window and paste it below.
    - ![](https://i.imgur.com/ew9GTrY.png)
# Tech Journal Questions for Lab
Record the following for the ipconfig, ping, tracert, and nslookup commands:
What information does each command provide?
- ipconfig
  - This command displays all of the current IP addresses assigned to a machine, as well as DNS settings.
- ping
  - This command tests whether or not a host can be connected to by your system.
- tracert
  - This command determines the route to a specific web address and displays to you how it got there.
- nslookup
  - This command is mainly used to determine the IP address of a specific host, or the domain name of an IP address.
How do you use each one?
- ping/tracert
  - Type the respective command into the command prompt, followed by a space and the name of the desired host/website.
- ipconfig
  - Simply run ipconfig, or ipconfig /all
- nslookup
  - Run the nslookup command, and in the field with the ">" type the desired host/website.
- Document how you open a command prompt on Windows.
  - The command prompt can be opened on windows by pressing the Windows key, typing "cmd" and pressing enter.



