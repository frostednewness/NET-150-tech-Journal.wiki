Lab 1-1:
The ping command is commonly used to troubleshoot connectivity, reachability, and name resolution. It to test both the computer name and the IP address of the computer. The tracert command identifies the route a packet takes between your computer and the destination computer specified in the command. nslookup is an abbreviation of name server lookup and allows you to query your DNS service. The tool is typically used to obtain a domain name via your command line interface (CLI), receive IP address mapping details, and lookup DNS records. TO use the Ipconfig command you must type it into the command prompt and then hit enter. You can also use the command ipconfig /all to reveal more information. these Ip commands display the Ip information of the machine you are using. IN order to use the Tracert command you must type it into the command prompt and then enter your desired destination and then hit enter. To use the nslookup command you must type into the command prompt along with a desired domain name and then hit enter. How you open the command prompt is that you go into the start menu and lookup command prompt and then open it and preform the function you want. 

Lab 2-1:
To deploy a workstation you must select the end devices category and then drag it and drop it into the work space. And to use switches is the same process of dragging and dropping. In order to connect these devices with network cable you must go the connections section and select copper straight through and then link up the devices. To access a terminal on a packet traces PC you have to double click it then go to desktop and select the terminal function. 

Lab 2-2:
I found that the Wireshark ethernet interface was a good and easy to use interface to get the information I want. The filter I used the ICMP filter to find my pings. I found the mac address where the endpoint information is stored. To open the VM you must enter the username and password that you are provided. The only other command that I used was ipconfig. TO find the etehernet interface you must go into wireshark and look for where the ethernet related infromatino is stored. 

Lab 3-1:
In order to open the admin command prompt you can look up command prompt in the start menu and then to the right you must select run as administrator. To clear the ARP cache you have to use the "arp -d command in the command prompt to clear the cache. you can filter out certain packets in Wireshark by typing in different phrases like ICP to look for that specific traffic.  

Lab 3-2:
Step1: Open the Cisco packet tracer. Step2: Drag and drop any series of the router from the bottom of the interface into the middle of the working area. Step 3: Click the Router ->select then Physical->select then WIC-IT->switch off the router. To enter into administrative mode you must use a specific command in the command prompt in the packet tracer. To display information about the MAC address table, use the show mac-address-table command in privileged EXEC mode.

Lab 4-1:
I connected to the edge router through a wired connection through my workstation. The interface on the router was changed when we where doing the initial setup with customizing the address and editing the router information to my own preferences. 

Lab 5-1:
To convert it you must first break up the ip4 into 8 digit units and then convert each 8 bit octet to its decimal equivalent. After doing this step you can then move onto converting to decimal. A host ID can be found simply by ANDing the IP address in binary form with its respective default subnet mask (in binary form). To create a subnet mask within an ip you must calculate broadcast addresses and you must also look at the useable range of subnet masks. 

Lab 5-2:
step 1:
Calculate the Subnet Address.
step 2:
Find Host Range
step 3:
 Calculate the Total Number of Subnets and the host per sub net

To determine a broadcast address you must by calculating the bit compliment of the subnet mask, sometimes referred to as the reverse mask and then applying it with a bitwise. To find the range of useable ip addresses you must subtract two addresses from the total IP formula. Using the formula 2H-2 to calculate usable IPs.

Lab 6-1: 
If you must support X equal-sized subnets the amount of bits you would need for this subnet would be 27 bits for this purpose. 

Lab 9-2: 
To enter a static route through the command-line interface you must enter the cli and then enter the command show route to reveal the static routes.

Lab 10-1:
In the global configuration mode, enter the router rip command to enable RIP. In the RIP configuration mode, change the version of the protocol to 2 by using the version 2 command. route advertising relies on network-specific routes because they are the lowest common denominator.  Use the bgp force-to-advertise command to set the route that you want to advertise to a router. During a simulation you can use filters to view PDU details the inbound or outbound. I found this to be a very useful tool when looking at where the information is traveling. Certain routes should be advertised to make sure that the rip protocol is effective. These would be a distance vector routing protocol. 

Lab 10-2:
You view the routes in a router's routing table by bringing up the table to examine it. 

Lab 11-1: 
To create a VLAN in packet tracer you must first use the CLI console and then use the config command to configure the switch to your specifications. Enters configuration mode. Step 2 switch(config)# interface type slot/port. Specifies an interface to configure. To enable trunk links, configure the ports on either end of the physical link with parallel sets of commands. configure the ports on either end of the physical link with parallel sets of commands.

Lab 11-2:
If you are using a layer 2 switch the VLANs will not be able to communicate between each other, they will be totally separated, now if you want to enable communication between them, you need to use a layer 3 device in order to interconnect them in order to ping.