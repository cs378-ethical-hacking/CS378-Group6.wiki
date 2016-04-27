# Development/Responsibilities
Since our tasks are highly modularized, we assigned one task to each person:
### Tipparat Umrod
### Joel Henning
### Jeffrey Li
### Xinyi Wang


Since our tasks are highly modularized, we assigned one task to each person:

* Tipp developed the script for snmpwalk
* Joel did finger and nmap tool
* Jefferey piped files to HTML and parsed the data input
* Xinyi piped the nmap result to PDF

**Attributes:**
* **id (integer):** The assigned ID of the champion, arbitrarily assigned by our database.
* **name (string):** The name of the champion.
* **allytips (array):** An array of tips. These tips are used for champions that are on the given champion's team and provide helpful guidelines as how to work together most effectively/efficiently.
* **enemytips (array):** An array of tips. These tips are used for enemies of this champion and describe methods of countering this given champion.
* **championId (integer):** The assigned id of the champion, assigned by the RIOT API.
* **imageFileName (string):** The file path name for obtaining the champion's icon.
* **lore (string):** The lore/story of the champion.
* **partype (string):** This describes the type of the champion such as: jungler, support, tank, spell-caster, etc.
* **title (string):** The title of the champion.
* **attack (integer):** Specific stat for the champion.
* **defense (integer):** Specific stat for the champion.
* **magic (integer):** Specific stat for the champion.
* **difficulty (integer):** Specific stat for the champion.
* **passive_description (string):** A description of the passive ability.
* **passive_image_file_name (string):** The image path name for the champion's passive ability's icon.
* **passiveName (string):** The name of the champion's passive ability.
* **armor (double):** Specific stat for the champion.
* **armorperlevel (double):** Specific stat for the champion.
* **attackdamage (double):** Specific stat for the champion.
* **attackdamageperlevel (double):** Specific stat for the champion.
* **attackrange (double):** Specific stat for the champion.
* **attackspeedoffset (double):** Specific stat for the champion.
* **attackspeedperlevel (double):** Specific stat for the champion.
* **crit (double):** Specific stat for the champion.
* **critperlevel (double):** Specific stat for the champion.
* **hp (double):** Specific stat for the champion.
* **hpperlevel (double):** Specific stat for the champion.
* **hpregen (double):** Specific stat for the champion.
* **hpregenperlevel (double):** Specific stat for the champion.
* **movespeed (double):** Specific stat for the champion.
* **mp (double):** Specific stat for the champion.
* **mpperlevel (double):** Specific stat for the champion.
* **mpregen (double):** Specific stat for the champion.
* **mpregenperlevel (double):** Specific stat for the champion.
* **spellblock (double):** Specific stat for the champion.
* **spellblockperlevel (double):** Specific stat for the champion.
* **numberOfSkins (integer):** The total number of skins for the given champion. This is used in querying for the images within our image cloud.