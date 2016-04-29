## Complications

During the development and testing phases of our network tool, we ran across a series of rather tedious problems. Due to the version of nmap used as well as the inherent formatting of the scan’s output, the formats weren’t always consistent and required manually parsing for specific headers of the scan as well as possible unique cases such as possible timeouts or error warnings. When working with thorough and complete nmap scans, we noticed that our parsers were consistently breaking. Because many of our export tools required comma delimited input files (csv files), this made the nmap output particularly tricky to work with considering there were extra commas scattered throughout the result set. 

There were other issues regarding the export tools we used. Most of the initial tools we considered using that were better documented and had more community support were only supported by python3. With ReportLab, we had significant problems in getting the PDF to export correctly and the formatting made it difficult to control text position, sizing and other features that would have provided better usability for users.

One of the biggest inherent development flaws of our tool is its inability to actively support the vast capabilities and options provided by nmap. As mentioned above, due to the varying output formats of nmap, parsing was significantly more difficult. Therefore, we actively selected some of the more important headers and hardcode them in our parser.

## Recommendations
One of the primary reasons for our tool is to facilitate the network mapping process by making debugging, vulnerability assessment and network analysis easier. Through this automation process, we were forced to remove some of the functionalities of some of the command line tools. Adding additional services and headers can be trivially. We also would like to allow user input to define their own nmap scan and create a GUI to selectively choose which headers they're looking for and selectively export those rather than dumping all of the headers/values in various formats. 

Possible Improvements in the future for **pdf generation**:
* Not using draw string for pdf creation, which makes words "searchable"
* Create pdfs with user preferences (i.e. add more options in command line and only create report for results satisfy the requirements)
* Better formatted

Possible Improvements in the future for **snmp**:
* Utilize `snmpget` to access specific information, like the router's name, for faster response/processing time
* Potentially brute forcing community string for `READ-WRITE`(default = private) in addition to `READ-ONLY` (default = public) to asses vulnerability further
* Brute forcing concurrently between snmpwalk and user enumeration to reduce time

Others:
* Different argument options for the user to choose when running the script