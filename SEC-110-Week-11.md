# Week 11 - Web Fundamentals and Security
## Internet vs. Web
* **Internet** - the computers and networks that make up the global network
* **Web** - a service that uses the internet to distribute and access programs and websites

***

## How Websites Work
* **Client-server model** - framework that allows clients to ask for information from servers
* **Web pages** - text files that are formatted with HTML
  * **static** - HTML, content stays fixed
  * **dynamic** - changes based on user input or real-time data (JavaScript, PHP)

### Front-end languages
* **HTML** (HyperText Markup Language) - standardized for most web pages, used to structure and style
  * tags like `<html>`, `<head>`, `<title>`, `<body>`, `<img>`, `<a>`, `<b>`
* **CSS** (Cascading Style Sheets) - used to create designs/presentation
* **JavaScript** - used to make interactive pages, runs on the client's computer, doesn't rely on servers

### HTML Forms
* web documents that accept user input (fields, buttons)
* can be exploited, attackers target them

***

## Web Hosting and Domains
* **URL** (Uniform Resource Locator) - unique identifier used to identify a resource on the internet
* the URL contains the domain name → DNS translates it to an IP
* **IP address** - unique number that identifies a device on the internet

### How browsers render websites
* **Request/response cycle** - browsers request data from servers, the server replies
* **Caching** - saves data on your computer temporarily so it can be easily accessed again

***

## HTTP Status Codes
| **Code** | **Meaning** |
| :--- | :--- |
| 200 OK | successful request from client to server |
| 400 Bad Request | server couldn't understand the request because the format is incorrect |
| 404 Not Found | requested website is not found |

***

## PHP (Hypertext Preprocessor)
* server-side scripting language used to create dynamic web pages
* handles forms, user authentication, interacting with databases
* runs on the server **before** sending HTML to the browser
> HTML = structure (front-end, page content and structure), PHP = logic (back-end, processing data, interacting with databases, dynamic content)
* **Web shell** - a malicious PHP file on a server that runs commands sent through the URL (example: shell.php?cmd=uname returns "Linux")

### HTTP Methods
* **GET** - requests data from a specified resource
* **POST** - sends data to a server to create/update a resource

***

## Common Web Attacks
* attackers target databases, inject malicious code, trick users into clicking things, and hide behind legitimate-looking applications
* **SQL injection** - injecting malicious code into SQL statements through web page input
* **XSS** (Cross-Site Scripting) - injecting malicious code into web applications
* **Clickjacking** - tricking the user into clicking a link that is something else
* **Man-in-the-browser (MitB)** - a Trojan installed on the user's browser

## Secure Web Practices
* use HTTPS instead of HTTP (unencrypted)
* **input validation** - check user input so users aren't making mistakes or attacks
* **security headers** - instructions that web programs send to browsers to help defend against attacks
