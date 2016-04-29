# Development/Responsibilities
Since our tasks are highly modularized, we assigned one task to each person:
### Tipparat Umrod (snmpwalk)
After running nmap scan, an output file and a dictionary got generated. `run_services()` takes in the result dictionary and execute the instruction based on the services. In this case, if port 161, which is snmp service is open, the script will run `snmpwalk` command with community string sets to `public`.

```
snmpwalk -v1 -c public <ip_address>
```

If the console output from snmpwalk is `Timeout`, we will bruteforcing the snmpwalk with community string from john's password.lst.
 
### Joel Henning (finger/user enumeration/hydra cracker)
* Joel did finger and nmap tool

### Jeffrey Li (nmap parser/export to bootstrap table)
* Jefferey piped files to HTML and parsed the data input

### Xinyi Wang (export to PDF)
* Xinyi piped the nmap result to PDF
