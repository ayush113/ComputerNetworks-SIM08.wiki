### Files changed<br>
<b>tcp-socket-base.h</b><br/>
A boolean variable m_abeMode was declared and set to false. This indicated whether the device is ABE capable or not. This attribute was used in the tcp-sock-base file to toggle the ABE feature.<br><br>
<b>tcp-socket-base.cc</b><br/>
The ABE attribute was added to the class from the header file so that can be used for testing. Further, the code segment to reduce the window size when ECN echo is sent is located i.e.function SendDataPacket. Here an if else condition is written that is dependant on the ABE variable. The factor of reduction of congestion window is lesser for ABE enabled devices. We have set Beta to 0.8 for ABE enabled devices and 0.5 if not.<br>
Case 1: if m_abeMode is true and ECE bit is set, sender reduces cwnd by beta (0.8)<br>
Case 2: if m_abeMode is false and ECE bit is set, sender reduced cwnd by beta (0.5) <br/>
### Code Snippet<br/>
<br/>

1. tcp-socket-base.cc
<br/><br/>
![](https://github.com/ayush113/ComputerNetworks-SIM08/blob/master/results/adding_abe_attribute.png)

2. tcp-socket-base.h
<br/><br/>
![](https://github.com/ayush113/ComputerNetworks-SIM08/blob/master/results/adding_abe_headerfile.png)


3. tcp-socket-base.cc in SendDataPacket() 
<br/><br/>
![None](https://github.com/ayush113/ComputerNetworks-SIM08/blob/master/results/packet_handling.png)