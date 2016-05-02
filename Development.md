# Development/Responsibilities
Since our tasks are highly modularized, each individual members were assigned specific tasks:

### Tipparat Umrod (snmpwalk)
After running the initial nmap scan, an output file and dictionary is generated. `run_services()` then takes in the resulting dictionary and executes an instruction set based on the services requested. In this case, if the `Device type` is a router (which can potentially have an snmp service available), the script will then run an `snmpwalk` command with the community string set to `public` for that particular IP address, since `public` is a default community string. This can be demonstrated as follows:

```
snmpwalk -v1 -c public <ip_address>
```

If the console output from snmpwalk is `Timeout`, then the community string will be brute-forced using John the Ripper's `password.lst`.

```
snmpwalk -v1 -c <guessing_string> <ip_address>
```

If successful, the snmpwalk output will be saved to an output file.
 
### Joel Henning (finger/user enumeration/hydra cracker)
After the nmap scan is completed, `finger` will be run on any box that has port 79 open. `finger` will return the username of any users logged in on that specific box. The command below is run by the program with a list of the IP addresses:

```
finger -l @<ip_address>
```

Any usernames that are returned by the `finger` command are then run with hydra to try and brute-force ssh login credentials for those users. The password list used by the program is password.lst from John the Ripper which is the smaller of John's password files. Hydra is a brute forcing tool that can be used on any live service that requires a username and password login. This is to try and get access to any boxes that happen to have weak credentials to ssh in. The command to run hydra is:

```
hydra -l <username> -P <password_list> <service>://<ip_address>
``` 

### Jeffrey Li (nmap parser/export to bootstrap table)
Step 1 required manually parsing the nmap output. 

Step 1 required manually parsing the nmap output. Some of the most important headers (MAC Address, device type, port services, operating system details, etc) were selected from the scan, while some were intentionally left out. The headers and their associated values were then added to a dictionary which was then converted and written to a `.csv` file. The file was then taken in as an argument to the `csv_to_html' script and converted into an HTML bootstrap table (provides column/feature sorting).

### Xinyi Wang (export to PDF)
After the initial nmap scan (which is exported to a generic text file), the export script takes in this file as an file input stream and writes it to a PDF. To create a PDF file using our PDF converter tool, simply do the following (the script only requires a filename as input): 

```
python conver2PDF.py [-o] YOUR_NMAP_RESULT_FILE_NAME
```
The program will parse the input from the nmap result file and output it to a pdf file called `scanOutput.pdf`. Your nmap result file will be ideally pure text file as the input read it in and take it as strings <br>
The choice in the bracket is optional