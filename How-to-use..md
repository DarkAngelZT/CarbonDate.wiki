##For old version  
`python local.py <your url>`

##For new version**  
--still in development--  

**Module manipulating** 
***
 

Options | Function  
----------------------|----------------------  
-a, --all                    |     Loading all modules (default)  
-m [module names]     |     Specify mode, only load given modules  
-e [module names] | Exclusive mode, load all modules except the given modules    
-lm | List all the module available in the system  

*System functions*  

Options | Function  
----------------------|----------------------  
-v | Enable verbose output  
-t \<Time in Seconds\> | Set time-out for services, avoid forever-waiting for a single service   
  
  
  
**Developing mode**  
***********
First you have to add -dev in the beginning of all options to turn on the development mode

Options | Functions
---|---
-dev | turn on the develop mode
-am \<file\> | add module script (currently only support python script)
-rm \<file\> | remove module script (currently only support python script, with no sub folders)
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
