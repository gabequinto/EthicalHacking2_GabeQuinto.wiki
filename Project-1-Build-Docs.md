### Download EasyChat Server 3.1
Navigate to the following address: https://www.echatserver.com/ and select 'Free Download version 3.1'
![image](https://user-images.githubusercontent.com/78443183/196838796-6b9c0449-c460-46d7-a35b-863609f8a909.png)

Once downloaded, run the installer and follow all defaults. The 'Ready to Install' page should be the same as what is below:
![image](https://user-images.githubusercontent.com/78443183/196840467-fe0cacdc-6b02-4970-be95-8ed211f18336.png)

Once downloaded you will be met with the option below:    
![image](https://user-images.githubusercontent.com/78443183/196840537-6c62dd79-a9f7-4e03-9041-74d61db3d18e.png)

Select 'Try it!' for a free trial of this software. After selecting this, if it is the first time this software is being loaded, 
you may need be met with a popup regarding permissions. For the purposes of this lab select 'allow'. Once that is done you will be met with the screen below showing that the easychat server is running.     
![image](https://user-images.githubusercontent.com/78443183/196840593-31f7b284-f41f-468b-bb12-0041a16a8815.png)

### Windows Configuration
Some windows configuration is required to allow this exploit to work. The first configuration is to turn off real-time protection and cloud-delivered protection as this is needed to allow the metasploit module to properly exploit.   
![image](https://user-images.githubusercontent.com/78443183/197417324-ee7ee392-6e5c-4d60-8884-a0bba8b77333.png)


The next configuration needed is to create a 'backup' file where I stored the password hash for a privileged user. The first step to do this is to use the command `reg save hklm\sam c:\sam` and `reg save hklm\system c:\system` to dump the sam and system files.   
![image](https://user-images.githubusercontent.com/78443183/197418123-e66fbd40-dbda-4ad3-8b86-af8d9f2bf926.png)


To then extract the actual hashes, transfer these files to a kali box and run the following command `impacket-secretsdump -sam sam -system system LOCAL`  
![image](https://user-images.githubusercontent.com/78443183/197418495-1c9b3132-b9a4-43c0-b5d0-622b86f9a4f8.png)  

Following this hide the admin accounts hash somewhere on the box. Personally, for the purposes of this project I just stored the hash in a text file located in the following directory 'C:\Backups\legolas.txt'.   



The next configuration is to allow ssh connections to the target. To do this, open-ssh needs to be installed. First go to 'Apps & features' and select 'optional features' 

![image](https://user-images.githubusercontent.com/78443183/197583361-46505f7d-a124-4d7c-84cf-ab455eb77687.png)  
 
 From here select 'Add a feature'
    
![image](https://user-images.githubusercontent.com/78443183/197583316-fa577f28-7937-4c0c-872e-5827d5978090.png)

Finally select 'OpenSSH Server' and select 'Install'  
![image](https://user-images.githubusercontent.com/78443183/197583208-d57b5eb7-23d4-45d4-a83b-eb2c3e2ebd7f.png)

Then to ensure that this service starts on startup, search for 'Services' and select 'Run as administrator'    
![image](https://user-images.githubusercontent.com/78443183/197584450-144fb1c4-cedc-495d-8ff1-be8fcc704738.png)
 
Then find 'OpenSSH SSH Server', right click on it and select 'Properties' and set the startup type to 'Automatic'  
![image](https://user-images.githubusercontent.com/78443183/197582898-fa822405-4ffb-4f41-af66-da54de5ce5a2.png)


### Startup Note
One thing to note is that unfortunately, Easy chat will not start automatically after being powered off. This application must be manually turned on each time the box is to be exploited. To do this launch the Easychat application and follow the steps for starting it after installation. 
