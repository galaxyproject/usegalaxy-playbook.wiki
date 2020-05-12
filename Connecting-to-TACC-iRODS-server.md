1. Get iRODS credentials file for Test from Nate
2. Get iRODS server URL, and username/password by running the following command on your laptop:
* gpg -d ~/irods-creds.gpg
* irods-creds.gpg is the name of the credentials file in step 1
* May have to enter your SSH key pass phrase 
3. SSH to stampede server (replace 'kxk302' with your TACC user id)
* ssh kxk302@stampede2.tacc.utexas.edu
* Enter TACC password and token code (get TACC Token code from app on your iPhone)
4. Load iRODS module into shell
* module load irods
5. Run iinit command
* Use server name, and username/password from step 2
* zone name is 'galaxy', and port number is 1247