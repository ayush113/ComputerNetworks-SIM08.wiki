With ABE the sender responds less aggressively to congestion, i.e the backoff is comparatively lesser. Without ABE  the sender reduces congestion window by half in response to marked packets whereas with ABE the sender reduces it by a smaller amount. We have set the backoff factor(Beta) to 0.75, i.e the number of packets transmitted is equal to cwnd x 0.75.<br>

<b>1. Without ABE <b>

 ![](https://github.com/ayush113/ComputerNetworks-SIM08/blob/master/results/cwndgraphs/noabe/A1.png)<br>

<b>1. Without ABE <b>

![](https://github.com/ayush113/ComputerNetworks-SIM08/blob/master/results/cwndgraphs/withabe/A2.png)<br>

We observe that the drop in cwnd is larger in the first case which implies the backoff is more aggressive without ABE. 

