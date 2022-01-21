# Data
## Binary/Hexadecimal
### Definition
Binary is a number system that uses 2 as its base, as opposed to decimal with 10. This means that the only possible values are 1 and 0. Binary is how computers communicate with each other at the lowest level. 

Hexadecimal is a number system that uses 16 as its base, which means that a single digit in hexadecimal can be 0-9 and then a-f, allowing 16 possible values for each digit. Hexadecimal is typically used for color codes. 

### Application in PBL

There are several places in which hexadecimal is used for color codes in our project:
```
.light-theme {
    --bg-color: #cfb8b0;
    --main-color: #64483f;
    --secondary-color: #fed2b9;
    --tertiary-color: #A67B5B;
    background-color: var(--bg-color)
}
.dark-theme {
    --bg-color: #8e6e64;
    --main-color: #fed2b9;
    --secondary-color: #64483f;
    --tertiary-color: #B87333;
    background-color: var(--bg-color)
}
```
## Bit
### Definition
A bit is simply one digit in binary. A bit can be either a 1 or a 0. 
### Application in PBL
Bits were used as part of the binary minilab in trimester 1. 

![](https://i.imgur.com/5Xt3Xq1.png)
![](https://i.imgur.com/nr3pW42.png)
## Nibble
### Definition
A nibble is 4 bits, or half a byte. Since it is 4 bits, it can also be represented as one hexadecimal digit. 

## Byte
### Definition
A byte is 8 bits. A byte can represent various characters, as well as numbers between 0 and 255. Bytes are typically used as a measure for storage and file size (Megabyte, Gigabyte). 

## Lossless/Lossy compression
### Definition
Lossless compression is a form of compression in which the original file/data remains as it is. Once the compressed data has been received, the recipient can then decompress it to view all of the original data with no loss of data. 

Lossy compression involves some data being lost in the compression process in order to compress the data even more and thus increase transfer speeds. Lossy compression permanently deletes data. 

## Meta Data
### Definition
Metadata is data that provides information about some other data. For example, metadata for an image could include the photographer, the type of image (png, jpg), file size, etc. Metadata does not provide information about the content of the data itself. 

### Application in PBL

Metadata was used in trimester 1 for the RGB lab, in which information was provided about the file size, format, source, etc. 

```
<div>{{image.file}}</div>
<div>{{image.format}}</div>
<div>{{image.size}}</div>
<div>{{image.label}}</div>
<div>{{image.source}}</div>
```
Runtime:

![](https://i.imgur.com/bgGeKR2.png)
# Computing
## Computer Network
### Definition

A computer network is a group of computers that communicate with each other and exchange information and resources. Computer networks are essential to all functions of the internet, such as emailing, websites, etc. 

## Parallel/Distributed Computing
### Definition

Parallel computing occurs when a processor splits a task into several, independent tasks that can be accomplished simultaneously in order to finish the larger task. This is opposed to sequential computing, when the various sub-tasks are done one after another. In parallel computing, the total time is the time it takes to accomplish the longest task. 

Distributed computing occurs when multiple computers/processors share resources (processing power, data) in order to accomplish a task. Even though various processors are used, they operate as a single system. 

# Protocols

## Protocol 

### Definition

A protocol is a pre-agreed set of rules that help define how data will be sent over the internet. For example, HTTP, IP, TCP, etc. 

## TCP
### Definition

TCP Stands for Transmission Control Protocol. It is the most commonly used protocol on the transport layer of the OSI Model. TCP makes sure that the data has been properly transmitted. It does this by creating a connection between server and client before sending the data packets. TCP also involves error checking, which means damaged or missing packets are re-sent.

## IP
### Definition
IP stands for internet protocol and is the basis of the modern internet. IP is on the Internet Layer of the OSI Model. This is where IP addresses come from. IP Addresses are how servers and clients are identified on the internet in order to exchange information. Every device on the internet has an IP address which is how it receives information and how it sends information to other devices. Every packet on the internet has the IP address of the sending and receiving device. IP is also involved in encapsulation of data into packets in order to be transported. 

## HTTP
### Definition
HTTP, or HyperText Transfer Protocol, is the predominant protocol on the Application layer of the OSI model. HTTP is what allows users to request web pages from a web server and what allows those servers to send the data back to the client. HTTP transfers hypertext between clients and users. HTTP has various methods, such as GET and POST, to allow requesting data and updating data respectively. 

### Application in PBL

HTTP and its methods have been used in all APIs in our project. 

![](https://i.imgur.com/JkAW0ey.png)
![](https://i.imgur.com/ekrTTle.png)

## Class
### Definition
A class is a code template or a blueprint which is used for creating objects. Classes provide initial values for the program that you may be running.

## Attribute
### Definition
An Attribute is data that is stored inside of a class or an instance. Attributes represent states or qualities of the class or method.

## Method
### Definition
A method is a programmed procedure that is defined as part of a class. Methods can be included in any object of that class. They can also be invoked/called at any point in the program, and reused to save time rewriting the same code.

## Object
### Definition
An object is an abstract data type that can contain different attributes. Objects have a state, which is the data, and a behavior, which is based on code.
 
## Procedures/Functions
### Definition
A procedure or a function is a block of code that can be called to at any point in a program to be ran. Functions can be very long sections of code that can be iterated at any time with just 1 line of code.

## Data/Procedural Abstraction
### Definition
Data abstraction is a filter of sorts that will only focus on the relevant attributes in an object while filtering out the extra/unnecessary attributes.

Procedural abstraction is when you write a procedure that will do nothing more or less than exactly what it's told to do. This is abstraction because the procedure does not focus on irrelevant info such as what might happen after the procedure and if it will create errors, and will just run the procedure.

## Sort
### Definition
Sort is a process that will reorganize items into a specified order.

## Search - Linear/Binary
### Definition
A linear search which individually look through each index from left to right order until it finds what it's looking for. Generally, this is considered a very basic and inefficient search method.

A binary search will continually divide the length of the index in two to divide up the work it needs to do, and eventually it will stop dividing once it finds the term. This is more efficient than a linear search.

![](https://i.imgur.com/gNmFzCa.png)
## Blueprints
### Definition
A blueprint is a guide or an outline for a software to follow to guide the process you are trying to run.

## GET

### Definition

A Command often used to get data from a web server.

### PBL Usage

Get was a command used in our PBL to gather weather data in trimester 1.
![](https://cdn.discordapp.com/attachments/843969414377504818/933827715449110639/unknown.png)

## POST

### Definition

Post is a command used to send data to a server.

### PBL Usage

POST was commonly used to set up our pages in our website with flask.
POST was also used on several of the forms in order to send data and update the page with that data. 

![](https://i.imgur.com/zzvYgRp.png)
![](https://i.imgur.com/cWvf3oA.png)
![](https://cdn.discordapp.com/attachments/843969414377504818/933827830104588348/unknown.png)

## MVC

### Definition

MVC is an acronym that stands for Model, View, and Controller. It is a design pattern that describes the relationship between user interfaces (terminal, websites, code) and databases. For example, you will use MVC to create tables and manage elements in a database.

The Model part refers to the structure of the application, the backend. In our project, this is the main.py file. The model defines the data that the application should contain. 

The View is the frontend, the UI. The view part is what the user sees and interacts with. 

The Controller manages the user input and updates the model.

![](https://i.imgur.com/nJaE3aa.png)
![](https://i.imgur.com/h9VxqzI.png)

## CRUD

### Definition

CRUD is another acronym that refers to the direct commands of operating a database: Create, Read, Update, and Delete. When interacting with a database, a user is often using these commands.

## FETCH

### Definition

Fetch refers to the act of accessing resources asynchronously across a network. In other words, Fetch is a method to gather data asynchronously.

## ASYNC

### Definition

Async allows methods to operate asynchronously, speeding up runtime and efficiency tremendously. An example of asynchronous programming can be found in node js, where async is a commonly used keyword that is able to resolve promises easily.

## REST

### Definition

REST is an acronym that stands for Representational state transfer, and is software architectural style used as a foundation for websites. This term is commonly referred to with RESTful API’s, which follow this framework.

## API/LIBRARY

### Definition

An API is an acronym that stands for Application Programming Interface. APIs allow data to be fetched from web pages, apps, and much more. Libraries is a collection of resources used in modern programming languages, and many libraries serve the purpose of making communication with API’s simpler.

### PBL Example

This block of code interacts with a weather API using the requests library with python. It returns the weather data of a supplied longitude and latitude.

## OOP

### Definition

OOP stands for Object Oriented Programming. It is a computer programming model that is specifically based on objects, or abstract data. Many coding languages today are Object Oriented programming languages.

### Application in PBL
OOP was used in the model for the database in order to define the fields and the behavior of the database. It was also used in the palindrome algorithm. 
<details>
<summary>Show Code</summary>
![](https://i.imgur.com/quFo4nM.png)
![](https://i.imgur.com/yBFVCud.png)
</details>
