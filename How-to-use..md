## For Server running 
`./main.py -s`  
or  
`python server.py `
### How to add your module:

1. Name your module main script as cdGet\<module name\>.py 

2. And ensure the entry function is named  
`get\<module name\>(url,outputArray, indexOfOutputArray,verbose=False)`

 for example your module name is Service,  
 then the script should be named cdGetService, and interface function should be named  
 `getService (url,outputArray, indexOfOutputArray,verbose=False)` 

1. Copy your scripts and to folder ./modules, then the system will automaticaly detects and loads it.  

**You can also define your module display name by initializing the variable**  
`moduleTag='module name'`  
in the beginning of the script. This string will be displayed on the result.  

**Define your own interface**  
If you want to define your own interface function name, simply initialize the variable in the beginning of the script:  
`entry=‘Function name’`  

###If your module have sub-module:

*     If the sub-script is in a subfolder,bring folder with your script, carbon tool will ignore subfolders while loading 
*     If the sub-script is not in a subfolder, after copying it to ./modules folder, add them into config file, under 'SystemUtility' field  


##For Local execution 
`./main.py -l  {search,dev} [options]`  
or  
`python local.py [-h] {search,dev}`

**Search mode** 
***
format  
`./main.py -l search [-a | -m MODULE [MODULE ...] | -e MODULE [MODULE ...]] [-t TIMEOUT] [-v] URL`  
or  
`local.py search [-h] [-a | -m MODULE [MODULE ...] | -e MODULE [MODULE ...]] [-t TIMEOUT] [-v] URL`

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
`./main.py -l dev [-lm] [-ak KEY VALUE] [-rk KEY] [-lk]`
or  
`local.py dev [-h] [-lm] [-ak KEY VALUE] [-rk KEY] [-lk]`

Options | Functions
---|---
-lm | List all the module available in the system 
-ak \<keyname\> \<key\> | add/update api key, system configuration, etc.
-rk \<keyname\> | remove configuration key pair
-lk | list all the configuration key-value pair (**Environment value will overwrite certain value during runtime**)  

*System configuration environment path*

Path | Value  
---|---
CD_Bitly_token | Your bitly access token
CD_Bing_key | Your bing search API key  
CD_Server_IP | IP of your carbon date tool host server
CD_Server_port | Port of your carbon date tool host server

