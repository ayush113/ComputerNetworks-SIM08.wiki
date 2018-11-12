<b>1. Files changed</b><br><br>
<b>tcp-socket-base.h</b><br/>
A boolean variable m_abeMode was declared and set to false. This indicated whether the device is ABE capable or not. This attribute was used in the tcp-sock-base file to toggle the ABE feature.<br><br>
<b>tcp-socket-base.cc</b><br/>
The ABE attribute was added to the class from the header file so that can be used for testing. Further, the code segment to reduce the window size when ECN echo is sent is located i.e.function SendDataPacket. Here an if else condition is written that is dependant on the ABE variable. The factor of reduction of congestion window is lesser for ABE enabled devices. We have set Beta to 0.8 for ABE enabled devices and 0.5 if not.<br>
Case 1: if m_abeMode is true and ECE bit is set, sender reduces cwnd by beta (0.8)<br>
Case 2: if m_abeMode is false and ECE bit is set, sender reduced cwnd by beta (0.5) <br/><br/>

<b>2. Testing of ABE feature:<br/><br/></b>
<b>Attempt 1 :</b>
To test our implementation of ABE we decided to build a dumbbell topology with a sender on the left side and and receiver on the right and two routers in the middle. To create a congestion we kept the bandwidth between the hosts and routers comparatively larger than the bottleneck bandwidth (link between the routers). The installed AQM mechanism we use is RED. To enable ECN we set the values of UseEcn and UseHardDrop to true and false respectively in our test file.<br>

<b>Analysis:</b>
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

<b>Attempt 2:</b>


Attempt 3. Testing ABE feature with Adaptive Red Tests:<br/>

<b>Topology and Attribute Values</b><br/>
The adaptive red tests file in traffic-control tests of ns-3 gives us a basic topology to test ABE. This topology has 2 senders and 2 receivers 