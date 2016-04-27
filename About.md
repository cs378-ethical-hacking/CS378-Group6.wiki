# Features

This project is composed of three feature sets, facilitating the network landscaping/discovery process typically required.

### Feature 1: Comprehensive nmap scan
Landscaping/discovery tool that, given a range of IP addresses, 1) runs a comprehensive nmap scan and exports a PDF/excel doc (essentially indexing the data for easy-searching) of all available services/ports available along with any corresponding system information,

### Feature 2: SNMP/Finger

### Feature 3: User enumeration

Landscaping/discovery tool that, given a range of IP addresses, 1) runs a comprehensive nmap scan and exports a PDF/excel doc (essentially indexing the data for easy-searching) of all available services/ports available along with any corresponding system information, 2) walks the snmp tree and parses for users/obtains additional user-information using finger, 3) utilizes metasploit and nessus to find any potential system vulnerabilities (also exported to PDF/excel).

That is an ambitious project, it will work.  You may need to limit the
scope of metasploit and nessus scans to complete the project. I don't want
to see it just recreate a nessus scan in a more clumsy way in order to
satisfy the technical requirements of the project.

So one idea might be to do all of the steps through user enumeration as
you describe below, and then run hydra against brute forceable services
using enumerated and default usernames rather than messing with metasploit
and nessus.