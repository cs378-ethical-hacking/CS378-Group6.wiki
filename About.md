# Introduction

The network assessment methodology can be roughly defined by the following steps: network discovery, host discovery, service discovery, host enumeration, service enumeration, network topology mapping, vulnerability testing, reporting, and remediation. One of the most crucial steps in almost any network environment is footprinting. Network footprinting is loosely defined as a means or process of accumulating data and defining a baseline of operation (in respects to vulnerability prevention/assessment). Some of the information obtained include open/closed ports, banners, operating system details, system version/architecture, much of which can provide invaluable information and reveal potential system vulnerabilities. It can also improve the ease at which they can be exploited.

The primary development and use of our tool serves as a means to automate this important subset of the network assessment methodology. We noticed that many of the more modern and basic command lines tools used widely in industry practices (i.e. nmap, snmpwalk, finger) simply end up dumping all of the information to console. In practice, and depending on the thoroughness or options selected for the scan, the amount of data collected can be rather tedious to debug or analyze. Therefore, the primary purpose of our tool is to not only automate the process, but export the data to a series of readable-friendly formats such as PDF and sortable bootstrap tables.



### Comprehensive nmap scan
To accomplish our tool, we focused on three different parts of the footprinting process. We first began with a comprehensive nmap scan that checks the most common ports for each box on the network as well as does OS discovery to see what operating systems are being run on each of the boxes. This is the first step so that the general network topology can be discovered as well as provide any knowledge of any services running that may be potentially exploitable.

Once the nmap scan is done the data is parsed through, an snmpwalk is done on the network to discover the name of the router and to see if there is an tftp server running in which the router config file can be grabbed [Check to see if this is good enough]. Then finger is run on any live box that has port 79 open. What finger will do is see if there are any users that are logged into that specific box and if so will get their username [AS WELL AS OTHER DATA NEED TO CHECK]. Any users that are gotten from finger are then used to try and ssh into any boxes that have a live ssh port. To do this the tool takes any usernames from the finger tool and uses hydra to try and brute force the password using the password.lst from the John the Ripper tool [Check if this is good]. blah blah blah, write more about the process. THIS IS THE INTRODUCTION!!!!

### SNMP/Finger


### User enumeration
The next thing that is done by our tool is to check to see if any of the live boxes on the network have ssh ports that are open. When a live ssh port is found, the usernames that were collected with the finger tool are then used with hydra to try and brute force any passwords to get into the box via ssh. ---THIS WILL BE CONTINUED---