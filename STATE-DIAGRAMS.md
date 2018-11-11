### State Diagram for congestion control in TCP<br/>

![No Image](https://github.com/ayush113/ComputerNetworks-SIM08/blob/master/StateDiagrams/TCP%20Congestion.png)<br/><br/>

#### Description given in [Congestion Control in TCP](https://github.com/ayush113/ComputerNetworks-SIM08/wiki/Congestion-Control-in-TCP)<br/>


### State Diagram for ECN in TCP<br/>

![No Image](https://github.com/ayush113/ComputerNetworks-SIM08/blob/master/StateDiagrams/1.png)
<br/>

The sender and receiver both have to be ECN capable, after negotiation between the sender and the receiver the sender sends the first TCP packet with both ECE and CWR bits set to 0, the sender then sends the packet with ECN bits set to 01, the router receives this packet and the AQM algorithms check for congestion, if the network is not congested as is the case in this diagram the router sends the packet ahead with ECN bits 01 denoting no congestion, the receiver on receiving this packet sends an ACK back to the sender with ECN bits set to 00 and ECE and CWR set to 0. The sender receives this ACK with the ECE and CWR bits set to 0, thus denoting that there was no congestion in the network.


![No Image](https://github.com/ayush113/ComputerNetworks-SIM08/blob/master/StateDiagrams/2.png)<br/>

The sender is initially unaware of the congestion in the network and sends ECE and CWR bit as 0. The router then detects congestion (buffer length > threshold level) and conveys about it to the receiver by setting ECN to 11. The receiver receives 11 in the IP header and conveys the message of congestion to the sender by marking ECE with 1 and CWR as 0 in the acknowledgement packet.In the TCP segment the senders sees ECE bit marked and responds to the congestion by reducing congestion window size. 

![No Img](https://github.com/ayush113/ComputerNetworks-SIM08/blob/master/StateDiagrams/3.png)<br/>
After receiving the TCP segment with the ECE bit set, the sender must acknowledge the congestion indication. Until the acknowledgement is sent, the receiver  continues to send packets with the ECE bit set. For acknowledgement, the sender sets the CWR bit in the TCP header. If the buffer is greater than the threshold in the bottleneck then ECN is set to 11 (CE) in the IP datagram by the router. The receiver sees the ECN bits of the IP datagram and sends back a packet to the sender with the ECN as 00 in the IP datagram and ECE = 1 and CWR = 0 in the TCP header.

![No img](https://github.com/ayush113/ComputerNetworks-SIM08/blob/master/StateDiagrams/4.png)<br/>
If there is no congestion present, the router does not change the ECN bits of the IP datagram and the receiver receives the acknowledgement of the congestion indication. It then sends a TCP packet with the ECE and CWR bit set to 0 as there is no congestion present as indicated by the ECN bits of the IP datagram. Upon receiving this packet, the sender goes back to the state with no congestion.

### State Diagram of ABE<br/>

![No Image](https://github.com/ayush113/ComputerNetworks-SIM08/blob/master/StateDiagrams/ABE.png)<br/>

