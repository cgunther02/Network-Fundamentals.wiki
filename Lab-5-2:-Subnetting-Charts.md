# Special Items To Include In Your Tech Journal:
What steps would you take to subnet a network?
- There are a number of steps I would take to subnet a network. First I would determine how many subnets are needed and allocate the appropriate amount of bits. From there I would figure out the subnet mask. From there, given the original IP address I would subnet the network by calculating the subnet addresses, broadcasts addresses, and the available host ranges

Given a subnet network address, how would you determine...
- The broadcast address?
  - If we had a network address of 212.12.24.0/26, we would determine the broadcast address by setting all of the bits in the host address to 1. For example, the host addresses of our network would be 212.12.24.63, 212.12.24.127, etc.
- The range of usable IP addresses?
  - Using the same network address of 212.12.24.0/26, we would add one and subtract one to the subnet and broadcast addresses respectively. For example, one of the available host ranges in this network could be 212.12.24.1 to 212.12.24.62.