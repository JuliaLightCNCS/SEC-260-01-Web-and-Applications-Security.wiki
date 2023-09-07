* The three parts of HTTP messages are: start line, headers, entity body
* There is a difference between response and request
* Start line and headers are just ASCII text
* Each line ends with a two-character end-of-line sequence consisting of a carriage return(CR) ASCII 13 and a line-feed(LF) character ASCII 10
* The end-of-line sequence is written as CRLF
* The entity body or message body is an optional chunk of text. This can be in binary, text, or empty. 
* The header and start line can't be empty
* All HTTP messages fall into two types: request messages and response messages
* Request messages request an action from a webserver
* Response messages carry the results of the request back to a client
* Request and response messages have the same basic structure
* Start lines are something all HTTP messages begin with
* Methods: GET(get a document from a server), POST(send data to server for processing(message body)), OPTIONS(determine what methods can operate on a server), PUT(store the body of the request on the server(message body)), HEAD(get just the headers for a document from the server) DELETE(remove a document from the server), and TRACE(trace the message through proxy servers to the server)
* 100 codes information, 200 codes are working fine, 300 codes redirect, 400 codes client error, 500 codes server error
* The response packet has a body and the request doesn't
* HEAD is identical to GET except server doesn't return the content in the HTTP response
* User agent can carry header information like browser name and version, OS name and version, and default language
* Accept-language: what language the client requests
* Accept-encoding: whether the client support g zip compression of HTML