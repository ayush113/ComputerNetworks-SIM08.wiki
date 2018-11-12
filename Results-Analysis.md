# Results and Analysis

### Attempt 1: Using our own topology
A simple dumbbell topology with one node on each side acting as a sender and<br/>
a receiver. On Enabling ABE for this topology we obtained results with some packets<br/>
marked as ECT, but no packets were marked as congested at the router.

### Attempt 2: Using RED tests
We used the RED test files from ns3 examples, we faced similar problems with marking of packets<br/>
at the router, moreover we were getting inconsistent results.

### Attempt 3: Using Adaptive RED
We used ARED tests files from ns3 as it suited our needs in terms of topology and ECN configurations,<br/>
we obtained inconsistent results at the beginning but we obtained correct results with packets being<br/>
appropriately marked at all ends, sender, receiver and routers.

### Final Attempt: Using another dumbbell topology
We used a topology with 5 leaf nodes on either side of the dumbbell, we obtained accurate results<br/>
from this topology under all conditions, we could conclude that ABE was working as described in the paper<br/>
and that the resulting network utilisation under congested network conditions was actually higher.

The following pages analyse the results obtained in the final attempt in detail.
## Results:

1. TCP header observations<br/>
[TCP header observations](https://github.com/ayush113/ComputerNetworks-SIM08/wiki/TCP-header-observations)
2. Cwnd observations<br/>

3. Throughput observations using pcap<br/>

4. RTT observations<br/>
