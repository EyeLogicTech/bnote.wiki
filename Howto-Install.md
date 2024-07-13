# Prerequisite
* Webserver with PHP, MySQL
* Local PC with git installed, if on Windows also install a Unix shell, e.g. MinGW

# Create Release and Upload to Webserver (1st time only)
* Create a directory, let's call it \<BaseDir\>
* Open a (MinGW)-shell and cd to \<BaseDir\>
* enter: git clone https://github.com/EyeLogicTech/bnote.git
* enter: cd bnote
* enter: cd BNote-Releases
* enter: ./build.sh 4.0.3
  * (replace 4.0.3 by the version number you want to build)
  * find the output in folder tmp

Note: Unfortunately, the "vendor" directory is missing. I have no clue where it came from in the public BNote releases, so just copy it from one of the original releases:
* Open zip file: \<BaseDir\>\BNote-Releases\BNote\Major\bnote_release-400.zip
* extract the folder BNote\vendor to \<BaseDir\>\BNote-Releases\tmp\BNote

Upload everything in \<BaseDir\>\BNote-Releases\tmp to your web server.

# Copy files to Webserver (on updates)
When the database changes, you do not need to make a new release as explained in the previous section. It is sufficient to copy the modified files from \<BaseDir\>\BNote to the web server.

# Configure BNote on Webserver
After all files are copied, open a browser and navigate to \<URL of your server\>/install.php
Answer all questions.

# Special Configuration for Bancanta
The official BNote scripts are altered by Bancanta to include a new module "Stimmbildung". The following data is required by that module, it needs to be set up manually in the databse:

* table 'module'
  * add row (36,'Stimmbildung','people-fill','main');
* new tables:
  *	create table stimmbildung_slots (
		id INT(11) PRIMARY KEY AUTO_INCREMENT,
		name VARCHAR(255) NOT NULL
	);
  *	create table stimmbildung_config (
		id INT(11) PRIMARY KEY AUTO_INCREMENT,
		name VARCHAR(64) NOT NULL,
		intval INT(11)
	);
* new contact groups:
  * Stimmbildung
  * Stimmbildung Admin
* added custom fields (can be done in setup screen when logged in as Admin):
  * techname=stimmbildung_slot, txtdefsingle=Stimmbildung Slot, txtdefplural=Stimmbildung Slot, fieldtype=INT, otype=c, public_field=0
  * techname=stimmbildung_done, txtdefsingle=war in Stimmbildung, txtdefplural=war in Stimmbildung, fieldtype=BOOLEAN, otype=c, public_field=0
  * techname=stimmbildung_alone, txtdefsingle=Alleine in Stimmbildung, txtdefplural=Alleine in Stimmbildung, fieldtype=BOOLEAN, otype=c, public_field=0
  * techname=stimmbildung_rehearsal, txtdefsingle=Stimmbildung findet statt, txtdefplural=Stimmbildung findet statt, fieldtype=BOOLEAN, otype=r, public_field=1
