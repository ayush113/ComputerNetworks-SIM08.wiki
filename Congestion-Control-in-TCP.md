Traditional Congestion Control in TCP with state Diagram

All TCP connections start with Slow Start where the cwnd is initially set to a small value. As the sender starts receiving acknowledgements the sender increases its cwnd by 1 MSS for each acknowledged packet.The outflow of packets starts with a slow rate but grows eventually.


Way to exit Slow Start:
1. The Slow Start phase ends when either there is a packet loss or the sender window reaches the sshthresh value. In case of a packet loss which is inferred by receiving three duplicate acks, the system enters fast recovery.
2. In case of the reaching sshthresh the system enters congestion avoidance mode.

In CA mode the sender increases cwnd by 1 MSS. The system remians in this state as long as it receives acknowledgements according to sequence numbers.
Ways to exit CA mode:
1. A timeout event will force the system to go back to slow start i.e setting cwnd to 1 MSS and sshthresh = cwnd/2.
2. On receiving 3 duplicate acks the system enters fast recovery.


In fast recovery





