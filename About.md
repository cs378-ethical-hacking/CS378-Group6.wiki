# Introduction

The network assessment methodology can be roughly defined by the following steps: network discovery, host discovery, service discovery, host enumeration, service enumeration, network topology mapping, vulnerability testing, reporting, and remediation. One of the most crucial steps in almost any network environment is footprinting. Network footprinting is loosely defined as a means or process of accumulating data and defining a baseline of operation (in respects to vulnerability prevention/assessment). Some of the information obtained includes open/closed ports, banners, operating system details, system version/architecture, much of which can provide invaluable information and reveal potential system vulnerabilities. It can also improve the ease at which they can be exploited.

The primary development and use of our tool serves as a means to automate this important subset of the network assessment methodology. We noticed that many of the more modern and basic command lines tools used widely in industry practices (i.e. nmap, snmpwalk, finger) simply end up dumping all of the information to console. In practice, and depending on the thoroughness or options selected for the scan, the amount of data collected can be rather tedious to debug or analyze. Therefore, the primary purpose of our tool is to not only automate the process, but also to export the data to a series of more readable and user-friendly formats such as PDF sortable tables.



### Comprehensive nmap scan
To accomplish our tool, we focused on three different parts of the footprinting process. We first began with a comprehensive nmap scan that checks the most common ports for each box on the network as well as does OS discovery to see what operating systems are being run on each of the boxes. This is the first step so that the general network topology can be discovered as well as provide any knowledge of any services running that may be potentially exploitable.

### SNMP
Once the nmap scan is complete, we pipe the results to a simple output file where it can be easily parsed. The next step involves performing an snmpwalk on the network to discover the name of the router(s) and to see if there are any tftp servers running. In order to perform snmpwalk on the router(s) successfully, brute forcing `community string` from `password.lst` was implemented. Depending on the brand (usually Cisco) and version of the routers, we can potentially grab its configuration file providing even more additional information. It is important to note the significance of these files as they contain software commands used to customize the functionality of the routing device as well as identify/provide other administrative information.

### Finger
Following this step, finger is run on any live box that has port 79 (finger port) open. What the ‘finger’ command will do is see if there are any users that are logged into that specific box. If so, it can provide the user’s login information including their real name, terminal name, home directory, shell information, and administrative access privileges. 

### User enumeration
As the last step, any users that are obtained from ‘finger’ are then used to try and ‘ssh’ into any boxes that have a live/open port 22 (ssh port). Informally, to do this, the tool takes the obtained users and uses hydra to try and brute-force the password using the ‘password.lst’ from the infamous John the Ripper password cracker. The command is: 

    hydra -l root -P /usr/share/john/password.lst ssh://[ip]

Brute forcing ssh is the next step for our tool because it is a good way to see if any of the user names that were found with the finger tool can be used to get into any boxes. Upon sshing into a machine on the network an attacker would then try and install malicious software or put back doors in place. That's why this would be the logical next step after mapping out the network. It is also possible to provide a list of usernames or an even more robust list of passwords to try and break into ssh.
