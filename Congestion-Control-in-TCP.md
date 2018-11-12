## Traditional Congestion Control in TCP with state Diagram


Tcp congestion control uses various techinques like slow start , congestion avoidance and AIMD to avoid congestion in network. The techniques are interleaved in the form of a FSM and the network changes state based on the occurrence of an event.The very earlier implementation of TCP did not include fast recovery but since the implementation of TCP Reno fast recovery has been included.

### A. Slow Start
All TCP connections start with Slow Start where the cwnd is initially set to a small value. As the sender starts receiving acknowledgements the sender increases its cwnd by 1 MSS for each acknowledged packet.The outflow of packets starts with a slow rate but grows exponentially eventually.
Way to exit Slow Start:
1. The Slow Start phase ends when either there is a packet loss. In case of a packet loss which is inferred by receiving three duplicate acks, the system enters fast recovery.<br>
2. In case of the reaching ssthresh the system enters congestion avoidance mode.

fas

### B. CA mode
In CA mode the sender increases cwnd by 1 MSS. The system remians in this state as long as it receives acknowledgements according to sequence numbers.
Ways to exit CA mode:
1. A timeout event will force the system to go back to slow start i.e setting cwnd to 1 MSS and ssthresh = cwnd/2.<br>
2. On receiving 3 duplicate acks the system enters fast recovery.<br>

### C. Fast Recovery
In fast recovery the network is trying to recover from the packet loss that forced the network to enter this state.
Ways to exit Fast Recovery:
1. As soon as the sender receives a proper acknowledgement number the system goes to CA mode.<br>
2.Or in case of a timeout the network goes back to SS by resetting cwnd.<br>





