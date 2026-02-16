# 3-1: Simple DHCP Relay Hardware Lab

### Overview

We made a basic DHCP relay using real world hardware. I did this lab with Nathan Kreit, Dylan Verge and Conner McCracken. 

### Equipment Used:

1. 1841 router will be an 1841 router!

2. 2960 switches can be small Netgear switches for simplicity

3. Laptop/server can be Foster Workstations booted to Kali Linux Thumbdrives 

### Network Diagram 

<img width="795" height="557" alt="image" src="https://github.com/user-attachments/assets/a3353e75-d4d7-42a7-99c3-8c3d3502f002" />

### How to create pools

1. Enable dhcp `service dhcp`

2. create a pool `ip dhcp pool _pool name_`

3. configure default gateway `default-router [ip-address]`

4. specify dns servers `dns-server [ip-address]`

5. seat lease duration `lease infinite` or `lease _days_`

6. exclude ip addresses from the pool `ip dhcp excluded-address [start-ip] [end-ip]`

7. verify with `show ip dhcp pool` and `show ip dhcp binding`

### Working with serverPool

server pools effectivly turn your rouyter into a dhcp server. 

### Assigning ip helper addresses

1. `enable`

2. `configure terminal`

3. select your interface, example `interface fastethernet 0/0`

4. `ip helper-address 192.168.1.10`

5. `exit`

6. save your config `end` and then `copy running-config startup-config` or `write memory`

7. test with `debug ip dhcp server events`

### Any issues you encountered

I do not remember encountering any issues.







# 4-1: Small Enterprise Class Lab (I didnt do this but ill try my best to make some notes for this grade)

Console access to Cisco MLS

1. connect with a console cable

2. connect with puttys serial option, use the following config:

Baud rate: 9600
Data bits: 8
Parity: None
Stop bits: 1
Flow control: None

Clear configuration from Cisco Catalyst

1. `enable`

2. `write erase` 

3. `reload`

4. make a clean slate with:

`write erase`

`delete flash:vlan.dat`

`delete flash:config.text`

`reload`

# 5-1 Small Enterprise-Class Lab

### Include any notes on using Packet Tracer

`enable`

`configure terminal`

`hostname Hospital-Router`

these commands get you in the right spot to be able to start properly configuring your environment

### Identify any issues your ran into and how you resolved- including commands to review configuration and status

The only issue that I had is that i forgot that the command `enable` puts you into the working mode, my solution was to ask Charlotte for help. 
