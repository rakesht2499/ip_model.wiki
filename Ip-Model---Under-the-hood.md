### About
Ip-model is a light-weight Data structure to perform operations on IP's efficiently.
We can add & remove Ip's, especially check the presence in O(1) time.


### Implementation
The Data Structure is designed by leveraging the advantages of Radix Tree.

### For IPv4:

***

Steps for adding, removing and checking Individual IP's:

- Convert IP in binary form, append the 4 8-bits as a single 32bit unit
- Insert/Remove the 32bit number into/from Radix tree

Time Complexity: O(1)

MAX_HEIGHT of IPv4 Tree would be 32 (number of bits in Ipv4)

### For IPv6:

***

Steps for adding, removing and checking Individual IP's:

- Convert IP to a number using the pre-defined library in python [ipaddress](https://docs.python.org/3.7/library/ipaddress.html)
- Insert/Remove the number into/from Radix tree

Time Complexity: O(1)

MAX_HEIGHT of IPv6 Tree would be 39 (Max length of an Ipv6 number)

### CIDR (Both Ipv4 & Ipv6):

***

Steps for adding and removing CIDR's

- Covert the given CIDR into a list of IP's
- Iterate over the list & follow the same steps in [Ipv4](#For-Ipv4)/[Ipv6](#For-Ipv4) for adding/removing Ip

Time Complexity: O(n), where n is the number of IP's in the subnet
