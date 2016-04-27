# Features

The network assessment methodology can be roughly defined in the following steps: network discovery, host discovery, service discovery, host enumeration, service enumeration, network topology mapping, vulnerability testing, reporting, and remediation. Many of the initial steps of network assessment revolves around defining a baseline of operation, such as determining open/closed ports (which might lead to potential vulnerabilities/attacks on more vulnerable ports), banner grabbing (used to obtain additional information about a computer system or services running), OS guessing, or the system’s architecture, which we can define generically as “network footprinting”. 

Footprinting the network is generally one of the first and primary concerns and actions taken during any vulnerability or network analysis/assessment. It provides information that can provide insight to any potential vulnerabilities on the system. Therefore, the primary use and development of our tool serves as means to automate this important subset of the network assessment methodology. This was accomplished through the use of various scripts to run commands and parse output as well as checking the results to find any potential vulnerable users on the network.

### Feature 1: Comprehensive nmap scan
Landscaping/discovery tool that, given a range of IP addresses, 1) runs a comprehensive nmap scan and exports a PDF/excel doc (essentially indexing the data for easy-searching) of all available services/ports available along with any corresponding system information,

### Feature 2: SNMP/Finger

### Feature 3: User enumeration
