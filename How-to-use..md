##For old version  
`python local.py <your url>`

##For new version**  
--still in development--  
local.py [-h] {search,dev}

**Search mode** 
***
format  
local.py search [-h] [-a | -m MODULE [MODULE ...] | -e MODULE [MODULE ...]] [-t TIMEOUT] [-v] url

*Module manipulating*

 

Options | Function  
----------------------|----------------------  
-a, --all                    |     Loading all modules (default)  
-m [module names]     |     Specify mode, only load given modules  
-e [module names] | Exclusive mode, load all modules except the given modules    
 

*System functions*  

Options | Function  
----------------------|----------------------  
-v | Enable verbose output  
-t \<Time in Seconds\> | Set time-out for services, avoid forever-waiting for a single service   
  
  
  
**Developing mode**  
***********
format  
local.py dev [-h] [-lm] [-ak KEY VALUE] [-rk KEY] [-lk]

Options | Functions
---|---
-lm | List all the module available in the system 
-ak \<keyname\> \<key\> | add/update api key, system configuration, etc.
-rk \<keyname\> \<key\> | remove configuration key pair
-lk | list all the configuration key-value pair (**Environment value will overwrite certain value during runtime**)  

*System configuration environment path*

Path | Value  
---|---
CD_Bitly_token | Your bitly access token
CD_Bing_key | Your bing search API key  
CD_Server_IP | IP of your carbon date tool host server
CD_Server_port | Port of your carbon date tool host server

