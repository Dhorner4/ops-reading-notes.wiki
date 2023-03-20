* What is the main purpose for implementing NAT on a network?
to allow multiple devices to access the internet through a single public address. 

* At what layer of the OSI model does NAT happen?
Transport layer

* What happens to packets when NAT runs out of addresses in the pool of available IPs?
the packets will be dropped and an internet control message protocol host unreachable packet to the destinations is sent. 

* What disadvantage does using NAT pose for routers?
The router being a network layer device, should not tamper with port numbers, but it has to do so because of NAT.