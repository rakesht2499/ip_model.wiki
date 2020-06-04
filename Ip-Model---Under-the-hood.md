### About
Ip-model is a light-weight Data structure to perform operations on IP's efficiently.
We can add & remove Ip's, especially check the presence in O(1) time.


### Implementation
The Data Structure is designed by leveraging the advantages of Radix Tree.

### Older Approach:

***


Steps for adding, removing and checking Individual IP's:

- Convert IP in binary form, append the 4 8-bits / 8 16-bits as a single 32bit/128bit unit
- Insert/Remove the 32bit/128bit number into/from Radix tree

Time Complexity (Add, Remove, isPresent): O(1)

MAX_HEIGHT of IPv4/Ipv6 Tree would be 32/128 (number of bits in Ipv4/Ipv6)

### Current Approach:

***

Steps for adding, removing and checking Individual IP's:

- Convert IP to a number using the pre-defined library in python [ipaddress](https://docs.python.org/3.7/library/ipaddress.html)
- Insert/Remove the number into/from Radix tree

Time Complexity (Add, Remove, isPresent): O(1)

MAX_HEIGHT of Ipv4/IPv6 Tree would be 10/39 (Max length of an Ipv4/Ipv6 number)

### CIDR (Both Ipv4 & Ipv6):

***

Steps for adding and removing CIDR's

- Covert the given CIDR into a list of IP's
- Iterate over the list & follow the same steps in [Ipv4](#For-Ipv4)/[Ipv6](#For-Ipv4) for adding/removing Ip

Time Complexity (Add/Remove): O(n), where n is the number of IP's in the subnet
