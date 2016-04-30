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
* Xinyi piped the nmap result to PDF <br>
The program basically read in everything in a specific file with input stream and write words to a pdf.
The python program requires a filename input. If you want to create a pdf file from using our pdf convert tool, do the following 
```
python conver2PDF.py [-o] YOUR_NMAP_RESULT_FILE_NAME
```
The program will parse the input from the nmap result file and output it to a pdf file called scanOutput. Your nmap result file will be ideally pure text file as the input read it in and take it as strings <br>
The choice in the bracket is optional