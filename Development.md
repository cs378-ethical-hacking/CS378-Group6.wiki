# Development/Responsibilities
Since our tasks are highly modularized, each individual members were assigned specific tasks:

### Tipparat Umrod (snmpwalk)
After running nmap scan, an output file and a dictionary got generated. `run_services()` takes in the result dictionary and execute the instruction based on the services. In this case, if the `Device type` is a router, which possibly has snmp service, the script will run `snmpwalk` command with community string sets to `public` on that ip address since public is a default community string.

```
snmpwalk -v1 -c public <ip_address>
```

If the console output from snmpwalk is `Timeout`, then the community string will be bruce forced with John's password.lst.

```
snmpwalk -v1 -c <guessing_string> <ip_address>
```

If successful, the snmpwalk output will be saved to an output file.
 
### Joel Henning (finger/user enumeration/hydra cracker)
After the nmap scan is completed, finger will be run on any box that has port 79 open. Finger will return the username of any users logged in on that specific box. The command below is run by the program with a list of the IP addresses:

```
finger -l @<ip_address>
```

Any user names that are returned by finger running are then run with hydra to try and brute force ssh login credentials for those users. The password list used by the program is password.lst from John the Ripper which is the smaller of John's password files. Hydra is a brute forcing tool that can be used on any live service that requires a username and password login. This is to try and get access to any boxes that happen to have weak credentials to ssh in. The command to run hydra is:

```
hydra -l <username> -P <password_list> <service>://<ip_address>
``` 

### Jeffrey Li (nmap parser/export to bootstrap table)
Step 1 required manually parsing the nmap output. Some of the most important headers (MAC Address, device type, port services, operating system details, etc) were selected from the scan. The headers and the associated values were then added to a dictionary which was then converted and written to a `.csv` file. The file was then taken in as an argument to the `csv_to_html' script and converted into an HTML bootstrap table (provides column/feature sorting).

### Xinyi Wang (export to PDF)
After the initial nmap scan, the scan is then exported to a generic text file. The export script takes in this file as an input stream and writes it to a PDF. The python script requires a filename input. To create a PDF file using our PDF converter tool, simple do the following:

```
python conver2PDF.py [-o] YOUR_NMAP_RESULT_FILE_NAME
```
The program will parse the input from the nmap result file and output it to a pdf file called scanOutput. Your nmap result file will be ideally pure text file as the input read it in and take it as strings <br>
The choice in the bracket is optional