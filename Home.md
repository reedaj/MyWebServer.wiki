### Lab 6: Python SMTP Server Running On Raspberry PI

## Components:
* Raspberry PI 1
* Wifi Adapter
* Keyboard

## Introduction:

This lab introduces us to the stateless HyperText Transfer Protocol. This protocol uses simple ASCII text to communicate between the client and server. 

## Part I: HTTP
+ [Server.py](https://github.com/reedaj/MyWebServer/blob/master/server.py)

When a client requests a file it sends a "GET /file/..." request. We respond by finding the file, and sending an "HTTP/1.0 200 OK\n\n" message if the file exists and a "HTTP/1.0 404 Not Found\n\n" message if the file doesn't exist. The file is sent with this 200 OK message byte by byte.

There is the possibility of other server side errors occurring. To resolve these errors the code can be wrapped with a try: except: block. If an error occurs, we can notify the client with an "HTTP/1.0 500 Internal Server Error\n\n" message.

The file type must be checked before sending it off to the client. This is because different files have different types of encoding. The HTML file is encoded with simple "UTF-8" or "ASCII" format, but a .jpg or some other type of file uses a different type of encoding. To resolve this issue, the file extension can be checked, and sent to the client byte by byte without decoding. 

## Conclusion:
The HTTP protocol is simple, and effective. Using basic ASCII text, and a TCP server, a simple HTTP server can be set up and ran at home.