Welcome to the intercept-database wiki!


# Connection Commands

`dbCreateConnection configName`  
configName: \<STRING> The config name of the connection  
Creates a connection based on details in the config file in accounts.<configName>  


`dbCreateConnection connectionDetails`  
connectionDetails: \<ARRAY> [ip, port, user, pw, db];  

ip: \<STRING> the IP Address or Domain of the database server  
port: \<NUMBER> the port of the database server (usually 3306)  
user: \<STRING> the user to log in with  
pw: \<STRING> the password (duh)  
db: \<STRING> the database to use (Equal to `use <db>` SQL command)  

