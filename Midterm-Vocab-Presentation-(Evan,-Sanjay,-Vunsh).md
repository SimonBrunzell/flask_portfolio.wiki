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