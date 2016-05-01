## Complications

During the development and testing phases of our network tool, we ran across a series of rather tedious problems. Due to the version of nmap used as well as the inherent formatting of the scan’s output, the formats weren’t always consistent and required manually parsing for specific headers of the scan as well as possible unique cases such as possible timeouts or error warnings. When working with thorough and complete nmap scans, we noticed that our parsers were consistently breaking. Because many of our export tools required comma delimited input files (csv files), this made the nmap output particularly tricky to work with considering there were extra commas scattered throughout the result set. 

There were other issues regarding the export tools we used. Most of the initial tools we considered using that were better documented and had more community support were only supported by python3. With ReportLab, we had significant problems in getting the PDF to export correctly and the formatting made it difficult to control text position, sizing and other features that would have provided better usability for users.

One of the biggest inherent development flaws of our tool is its inability to actively support the vast capabilities and options provided by nmap. As mentioned above, due to the varying output formats of nmap, parsing was significantly more difficult. Therefore, we actively selected some of the more important headers and hardcode them in our parser.

One issue with using the hydra tool is that brute forcing in general can take a very long time. Even with multiple threads all running at the same time the tool can take a long time. For the demonstration the environment had to be set up so that the boxes with ssh could be broken quickly with easy passwords, however in a real network environment the hydra command could take a very long time to complete. Brute forcing is also very loud so our tool would not be the best for use in a penetration test because it could be easily detected.

## Recommendations
One of the primary reasons for our tool is to facilitate the network mapping process by making the initial vulnerability assessment and network analysis easier. Through this development and automation process, we were forced to remove some of the functionalities of some of the command line tools. Therefore, we’d like to expand on the capabilities provided by these tools and utilize the various options/arguments provided by nmap. To tackle the expansive capabilities of nmap, the next step would be creating a GUI interface that allows users to selectively choose nmap options as well as headers/values to export. As a tool that serves to enhance usability, we understand that simply exporting and re-dumping the results is counter-intuitive.

Possible Improvements in the future for **pdf generation**:
* Not using draw string for pdf creation, which makes words "searchable"
* Create pdfs with user preferences (i.e. add more options in command line and only create report for results satisfy the requirements)
* Better formatted

### SNMP
For our snmpwalk service, we could utilize ‘snmpget’ to retrieve data from a remote hote and obtain specific information such as the host’s name and authentication information. Due to the nature of this task, it could be easily paired and done concurrently with our current user enumeration and brute-force cracking to reduce the overall runtime. Snmp also provides the level of access of the object (such as read or read/write), therefore we could brute the community strings for `READ-WRITE`(default = private) as well as `READ-ONLY` (default=public) to assess and determine any other vulnerabilities.

Others:
* Different argument options for the user to choose when running the script