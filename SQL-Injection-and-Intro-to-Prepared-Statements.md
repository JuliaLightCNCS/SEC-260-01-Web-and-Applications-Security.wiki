* Need to use input validation techniques like stripping characters and prepared statements

* Without a prepared statement the complete SQL query is sent to the server

* Prepared statements define the query first then sends parameters - defined by a ?. ? can be defined as a string, integer, etc

* A prepared statement is a template that is sent to the server and the server checks the syntax and initializes it for use

* During the execution the server binds the values to execute it using the internal resources - in this case ? becomes ?cname and must be interpreted as a string

* $stmt = execute()

* One variable must be bound for every column of the statements and must be bound after statement execution