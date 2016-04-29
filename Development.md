# Development/Responsibilities
Since our tasks are highly modularized, each individual members were assigned specific tasks:

### Tipparat Umrod (snmpwalk)
After running nmap scan, an output file and a dictionary got generated. `run_services()` takes in the result dictionary and execute the instruction based on the services. In this case, if port 161, which is snmp service is open, the script will run `snmpwalk` command with community string sets to `public`.

```
snmpwalk -v1 -c public <ip_address>
```

If the console output from snmpwalk is `Timeout`, we will bruteforcing the snmpwalk with community string from john's password.lst.
 
### Joel Henning (finger/user enumeration/hydra cracker)
* Joel did finger and nmap tool

### Jeffrey Li (nmap parser/export to bootstrap table)
Step 1 required manually parsing the nmap output. Some of the most important headers (MAC Address, device type, port services, operating system details, etc) were selected from the scan. The headers and the associated values were then added to a dictionary which was then converted and written to a `.csv` file. The file was then taken in as an argument to the `csv_to_html' script and converted into an HTML bootstrap table (provides column/feature sorting).

### Xinyi Wang (export to PDF)
* Xinyi piped the nmap result to PDF
