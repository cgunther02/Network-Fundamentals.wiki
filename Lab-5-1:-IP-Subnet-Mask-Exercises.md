# Special Items To Include In Your Tech Journal:
How do you convert a single octet within an IP address from decimal to binary?
- Say you had an binary octet of 10100110. Binary numbers start at 2^0 and go up from there, in this case since there are eight numbers it will go up to 2^7. Working left to right, we know the largest amount is 2^7, and since the binary bit is activated, that means we have 128. The next activated bit is 2^5, meaning we add 32. After that 2^2 is active so we add 4. Finally 2^1 is active, so we add 2. When we add all of these together we get 166.

How do you find the network and host ID within an IP address?
- You find the network/host ID within an IP address by using the subnet mask. Say you have the example IP address of 153.104.27.5 and the example subnet mask of 255.255.255.0. If the bit in the mask are set to 1, then that bit in the IP is part of the network ID, if it is set to 0, then that bit in the IP is part of the host ID. Therefore, because the first 24 bits of the subnet mask are set to 1, that means the first 24 bits of the IP address will  be the network ID. The last 8 bits of the mask are set to 0, meaning the last 8 bits of the IP address will be the host ID.

How do you create a subnet ID within an IP address?
- A subnet Id is created within an IP address by taking bits from the host ID. These bits are then added to the network ID, and now you have a subnet ID.