* Anyone who is able to access a HTTP packet can read the contents.

* A webform or HTML form on a web page allows a user to enter data.

* Form action ="welcome_get.php" method="get"

name: input type = "text" name="name"

* GET sends form data to the server in the url. Represented by a ?

* CRID = id 

* = is a variable

* POST Sends the data in the **body** of the request
ex: 

POST /test/demo_form.asp HTTP/1.1

Host femo-site.com

first_name=johnny&last_name=cyber

* GET requests can be cached, remain in the browser history, can be bookmarked, shouldn't be used with sensitive data, and have length restrictions