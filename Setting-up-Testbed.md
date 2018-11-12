## Testing of ABE implementation in ns3<br/><br/>
<hr>
<b>Attempt 1 :</b>
To test our implementation of ABE we decided to build a dumbbell topology with a sender on the left side and and receiver on the right and two routers in the middle. To create congestion we kept the bandwidth between the hosts and routers comparatively larger than the bottleneck bandwidth (link between the routers). The installed AQM mechanism we use is RED. To enable ECN we set the values of UseEcn and UseHardDrop to true and false respectively in our test file.<br>

<b>Analysis :</b>
For analysis we enabled pcap on all the links. We analysed the pcap files using wireshark which gives all details on IP and TCP header. The sender sends the receiver ECE = 1 and CWR = 1 to tell that it is ECN enabled and the receiver sends ECE = 1 and CWR = 0 for acknowledgement.

![Pcap file 1](https://github.com/ayush113/ComputerNetworks-SIM08/blob/master/StateDiagrams/cn1.png)<br/>
The above image shows the marking of ECE and CWR during TCP handshake.
<br/><br/>
![Pcap file 2 flags](https://github.com/ayush113/ComputerNetworks-SIM08/blob/master/StateDiagrams/cn2.png)<br/>
The above is a detailed picture of flags field in TCP header as sent by the sender.
<br/><br/>
![Pcap file 3 flags](https://github.com/ayush113/ComputerNetworks-SIM08/blob/master/StateDiagrams/cn3.png)<br/>
The above is a detailed picture of flags field in TCP header as acknowledged by the receiver.
<br/><br/>

<b>Error : 
The ECN capable connection was being established but the following packets were non-ECT and the pcap files were empty.</b>

<hr>

<b>Attempt 2 :</b> Realising the error might be in our topology, we ran RED test in the examples folder with UseEcn and UseHardDrop to true and false respectively. To create congestion we kept the bandwidth between the hosts and routers comparatively larger than the bottleneck bandwidth (link between the routers).

<b>Analysis :</b>
For analysis we enabled pcap on all the links. We analysed the pcap files using wireshark which gives all details on IP and TCP header. The sender sends the receiver ECE = 1 and CWR = 1 to tell that it is ECN enabled and the receiver sends ECE = 1 and CWR = 0 for acknowledgement. 

<b>Error : Some data packets were enabled with ECN but some were not despite setting the UseEcn and UseHardDrop accordingly. The second time the test was run, pcap files were empty.<b>

<hr>

<b>Attempt 3 :</b>We tried to analyse whether there was an error in our code change to the socket base. We ran adaptive RED test in the examples folder with UseEcn and UseHardDrop to true and false respectively. To create congestion we kept the bandwidth between the hosts and routers comparatively larger than the bottleneck bandwidth (link between the routers).

<b>Analysis :</b>
For analysis we enabled pcap on all the links. We analysed the pcap files using wireshark which gives all details on IP and TCP header. The sender sends the receiver ECE = 1 and CWR = 1 to tell that it is ECN enabled and the receiver sends ECE = 1 and CWR = 0 for acknowledgement. The Receiver sends ECN echo packets to the sender and it goes to fast transmission after a while.

<b>Error : The receiver continued to send ECN-echo packets back to the sender but the sender didn't set the CWR packets in response to this and it eventually went to fast recovery.<b>

<hr>

<b>Final Attempt:</b> We implemented changes suggested by the mentor to the topology. It was a dumbell topology consisting of 5 senders, 5 receivers and 2 routers. The bandwidth between each sender to router was set to 150mbps and the bandwidth between router to router was set to 150ms. 

<b>Analysis :</b>
For analysis we enabled pcap on all the links. We analysed the pcap files using wireshark which gives all details on IP and TCP header. The sender sends the receiver ECE = 1 and CWR = 1 to tell that it is ECN enabled and the receiver sends ECE = 1 and CWR = 0 for acknowledgement. The Receiver sends ECN echo packets to the sender and the sender responds with CWR bit set in its packets to the receiver.

<b>Code snippet :</b>










<b>Topology and Attribute Values</b><br/>
The adaptive red tests file in traffic-control tests of ns-3 gives us a basic topology to test ABE. This topology has 2 senders and 2 receivers 