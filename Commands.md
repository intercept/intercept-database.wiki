Welcome to the intercept-database wiki!


# Connection Commands

### `dbCreateConnection configName`  
configName: \<STRING> - The config name of the connection  
Creates a connection based on details in the config file in accounts.<configName>  


### `dbCreateConnection [ip, port, user, pw, db]`  
ip: \<STRING> - the IP Address or Domain of the database server  
port: \<NUMBER> - the port of the database server (usually 3306)  
user: \<STRING> - the user to log in with  
pw: \<STRING> - the password (duh)  
db: \<STRING> - the database to use (Equal to `use <db>` SQL command)  



# Building Queries

### `dbPrepareQuery query`  
query: \<STRING> - The SQL Query String  

### `dbPrepareQuery [query, bindValues]`  
query: \<STRING> - The SQL Query String  
bindValues: \<ARRAY> - List of values to bind to `?` in the query string.

Example: `dbPrepareQuery ["SELECT ? FROM ? WHERE ?=?", ["data", "table", "value", 5]]`
-> `SELECT data FROM table WHERE value=5`


### `dbPrepareQueryConfig configName`  
configName: \<STRING> - The config name of the query
Prepares a query based on details in the config file in statements.<configName>  

### `dbPrepareQueryConfig [configName, bindValues]`  
configName: \<STRING> - The config name of the query
bindValues: \<ARRAY> - List of values to bind to `?` in the query string (See above)
Prepares a query based on details in the config file in statements.<configName>  


### `dbBindValue value`  
value: \<STRING> OR \<NUMBER> OR \<BOOL> - Value to bind to the next unbound `?` in the query  

### `dbBindValueArray [value, value...]`  
value: \<STRING> OR \<NUMBER> OR \<BOOL> - Value to bind to the next unbound `?` in the query  
Binds multiple values to the next ? in the query, in same order as the ? occur in the query.  

Example: `_query = dbPrepareQuery "SELECT ? FROM ? WHERE ?=?"`  
`_query dbBindValueArray ["data", "table", "value", 5]`  
-> `SELECT data FROM table WHERE value=5`  

### `dbCopyQuery query`  
query: \<QUERY> - the query object returned by dbPrepareQuery  
Copies a query with all currently bound values.  
Example: `_query = dbPrepareQuery "SELECT ? FROM ? WHERE ?=?"`  
`_query dbBindValueArray ["data", "table"]`  
_query -> `SELECT data FROM table WHERE ?=?`  
`_copyOfQuery = dbCopyQuery _query;`  
_copyOfQuery -> `SELECT data FROM table WHERE ?=?`  
`_copyOfQuery dbBindValueArray ["value", 5]`  
_copyOfQuery -> `SELECT data FROM table WHERE value=5`  
_query -> `SELECT data FROM table WHERE ?=?`  
