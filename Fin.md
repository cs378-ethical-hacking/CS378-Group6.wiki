## Complications

The complications we had during development were tool choices. For example, many python tools can generate pdf and few of them are well documented. Many have different issues, i.e. PyPdf is incompatible with python3, ReportLab does not recognize escaped characters. Other complications in pdf creation are pdf formatting and a little difficult to control the text position.

## Recommendations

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