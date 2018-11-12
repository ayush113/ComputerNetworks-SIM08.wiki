The topology of out test is as described in final attempt in the page implementation details. It involves five senders and five receivers connected to two routers using a dumbbell topology.All point to point links have bandwidth 150 Mbps. The congestion is created as a result of higher bandwidth on the senders to router links than the bottleneck bandwidth between two routers.

Screenshots of pcap files:<br/><br/>1.
<br/>
![ECE is marked by receiver](https://github.com/ayush113/ComputerNetworks-SIM08/blob/master/results/ECN_marked.png)<br/><br/>
The above image is a screenshot of the pcap file which shows the receiver 10.0.10.2 marking an ECE bit in  the acknowledgement when the router informs the receiver of the congestion. The information is stored in the Flags field of TCP header.
<br/><br/>
2.<br/>

![CWR marked](https://github.com/ayush113/ComputerNetworks-SIM08/blob/master/results/CWR_marked.png)
<br><br/>
The above image is a screenshot of the pcap file which showsas the sender receives ECE bit marked in an acknowledgement it reduces its cwnd and sends CWR bit set to 1 in the TCP header.

