# VodafoneChat – Secure Multi-User Chat Application

A Python client-server chat application that supports encrypted messaging,
user authentication, and real-time communication.

## Features

- Multi-user chat system
- Client-server architecture
- Encrypted messaging
- User authentication
- Admin monitoring tools
- Logging system

## Tech Stack

Python  
Socket Programming  
Encryption  
Tkinter GUI  
Logging

## Architecture

Clients connect to a central server using TCP sockets.

The server:
- handles authentication
- manages active users
- broadcasts messages to connected clients
- logs session activity

## Project Structure

```
server.py        # chat server
client.py        # chat client
login.py         # authentication system
admin_panel.py   # admin interface
```

## How to Run

Start server

```
python server.py
```

Start client

```
python client.py
```

## Author

Georgios Tsipis  
BSc Computer Science 
