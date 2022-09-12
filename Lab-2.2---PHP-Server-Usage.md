In this lab we used a local php server to teach us about local file inclusion vulnerabilities. We used the command 'php -S 127.0.0.1 :9000' to start a local php server running on port 9000. It must be noted that the directory that you are in will be the directory that is hosted on the php server unless specified otherwise when starting the server. Also an index.php or index.html file will be need for this server to function. 

Flags:

-c : This will tell the php server to look for the file 'php.ini'  
-S : This will determine the address and port to use for the server  
-t : This will specify the document root for the server  