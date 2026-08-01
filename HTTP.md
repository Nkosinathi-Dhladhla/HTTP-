# HTTP - HyperText Transfer Protocol

## What is HTTP (HyperText Transfer Protocol)
HTTP is the standard protocol that web browsers and web servers use to communicate and exchange information on the world wide web. In simpler terms: You enter a websites URL into the browser, the browser sends an HTTP request to the web server, the server processes the request and sends back an HTTP response, which may include an HTML web page,, images, CSS, JS files, then the browser displays the content.

## What is HTTPS (HyperText Transfer Protocol) 
HTTPS is the secure version of HTTP. HTTP uses encryption (TLS/SSL) to protect data exchanged between your browser and the server. This is the for modern websites and is recommended whenever sensitive information is involved. 

## What is a URL? (Uniform Resource Locator)
- A URL is an instruction on how to access a resource on the internet
<img width="606" height="184" alt="Screenshot (9)" src="https://github.com/user-attachments/assets/97e450ca-3117-41e7-93a9-a8f445413d53" />

Scheme: Instructs what protocol to use for accessing resources. These protocols are HTTP, HTTPS, FTP (File Transfer Protocol -- used to transfer files between a client and a server over a network. Eg: upload website file to server, download files from the server.)

User: Some services require authentication such as username/password to login. 

Host: Domain name/IP address of the server you wish to access

Port: The port you will connect to, usually 80 for HTTP and 443 for HTTPS

Path: file name/location of the resource being accessed 

Query String: extra information sent to the request path. Eg: blog?id=1 would tell the blog path you wish to receive the article with the id of 1

Fragment: reference to a location on the requested page, typically used for long pages. 

## HTTP Methods
- HTTP methods are a way for the client to show their intended action when making a request.
- GET request = Gets information from the web server
- POST request - submits data to the web server
- PUT request - submits data to the web server to update information
- DELETE request - deletes information from a web server

## HTTP Status Codes
- When an HTTP responds, the first line always contains a status code informing the client of the outcome of their request and how to handle it.
-  100-199 = Information response: Tells the client that the request has been accepted and they can continue sending requests.
-  200-299 = Success: Tells the client that their request was successful.
-  300-399 = Redirection: redirects the client request to a different page/website
-  400-499 = Client errors: informs the client that there's an error in their request.
-  500-599 = Server Errors: Reserved for errors happening on server side, usually indicates a major problem with the server handling the request.

## Common HTTP Status codes
200 - OK: The request was completed successfully
201 - Created: A resource has been created, e.g: a new user/blog post
301 - Moved permanently: redirects the client's browser to a new webpage
302 - Found: Similar to 301 but this change is temporary and may change in future
400 - Bad Request: Tells the browser that something was either wrong or missing in the request.
401 - Not Authorized: Not allowed to view the resource until authorization is given. Most commonly with username and password
403 - Forbidden: No permission to view resource whether you are logged in or not
404 - Page not found: The page/resource requested does not exist
405 - Method not allowed: Request is not allowed. E.g: submit a GET request in a page that expects POST request
500 - Internal service error: Server encounted an error with the request and can't handle it properly 
503 - Service unavailable: Server cannot handle the request, its either overloaded or down for maintenance. 

## Headers 
- Headers are additional bits of data you send to the broswer

