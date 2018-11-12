# Alternative Backoff With ECN

Alternative Backoff with ECN (ABE)  is a proposed solution for handling throughput and latency.

### Characteristics :<br/>
Adding a difference in the way TCP handles packet loss and a ECN marked packet,which is a notification for congestion in the network.
TCP halves the congestion window in TCP New Reno.
With ABE, the handling of a lost packet is similar to normal TCP but ABE handles receipt of a ECN mark differently, in this the congestion window is reduced by a lesser degree than normal TCP packet loss response.

### Traditional: AQM and ECN<br/>
AQM along with ECN marks is supposed to give early congestion notification and lower the buffer occupancy. This might lead to under utilisation if the backoff is very aggressive as in the case of packet loss. This might lead to a completely empty buffer. 

### ABE:<br/>
With ABE the backoff is less aggressive and with consecutive ECN , the packets continue to back off slowly to ensure that the queue doesn’t become too big. 

ABE ensures higher throughput but it increases the latency due to queuing delay but it doesn't go above a certain threshold. We must explore the tradeoff between latency and throughput.
