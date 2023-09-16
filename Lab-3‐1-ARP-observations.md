1. A brief (one sentence) summary describing what you did in the lab.
I used Wireshark to understand how an ARP functions. 
2.Any commands or instructions that you found useful and will need to use again in the future.
The ARP-d command was one I found useful in clearing data and help me track how a ping interreacts with the router.
3.Any problems you ran into during the lab, and what troubleshooting steps you took to fix them.
I did not run into any substantial issues. 
4.  Specific questions
     1.  What do you see in the ARP request and reply?
We see the see the MAC address, the scoure of the IP Address and the destination IP address. 
     2. Can you discern the MAC address for the google DNS server or not?
No when we get the ARP apply it gives us the MAC address of the PC we are pinging because its only used within the Google's LAN.
     3. Can you explain what happened?
When you ping an IP address the broadcast a request across the network basically say "Hey who has the MAC address for this IP address?" And the Router sends reply saying that they know what the address so they should send the ping to them.