1. Files to be edited.<br/> <br/>
tcp-socket-base.cc<br/>
The congestion window is the number of unacknowledged packets on the sender side. Therefore , when any acknowledgement arrives the sender should check for ECE bits. If the sender gets a ECE bit set the sender reduces its window by less than 50 %. Therefore , we have changed the <b>function SendDataPacket </b>. <br/>
In the function,the sender checks if isABEon is true and if ECE bit is set in the acknowledgement.<br/>
Case 1: if isABEon is true and ECE bit is set , sender reduces cwnd by beta
Case 2: if isABEon is false and ECE bit is set , sender reduced cwnd by 0.5 <br/><br/>
2. Changes made in methods.<br/> <br/>
Only function SendDataPacket is being edited as mentioned above.<br/><br/>
3. Information to build after edits<br/><br/>