# Chat App with Socket Programming

A desktop-based real-time chat application built using Python socket programming and a graphical user interface. The application uses a client-server architecture over TCP sockets to establish communication between users.

## Features

* Real-time client-server communication
* TCP socket-based networking
* Graphical user interface
* User login with username and full name
* Live chat room
* Connection status monitoring
* Active directory for connected users
* Add User / Client functionality
* Logging support
* Organized project structure

## Technologies Used

* Python
* TCP Socket Programming
* CustomTkinter
* Threading
* Client-Server Architecture

## Project Structure

```text
Chat App with Socket Programming/
│
├── main.py
├── server.py
├── client.py
├── login.py
├── chat window.py
├── config.py
├── splash.py
├── requirements.txt
├── README.md
│
├── logs/
│   └── app.log
│
├── output/
├── backup/
├── documentation/
└── screenshot/
```

## How to Run

### Step 1: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 2: Start the Server

Open a terminal and run:

```bash
python server.py
```

Keep this terminal running.

### Step 3: Start the Application

Open another terminal and run:

```bash
python splash.py
```

### Step 4: Login

Enter your username and full name when prompted.

### Step 5: Connect

Open the **Connection** section and verify that the socket connection is active.

### Step 6: Start Chatting

Open the **Live Chat Room** to send and receive messages.

## Architecture

```text
┌──────────────┐
│   Client 1   │
└──────┬───────┘
       │
       │ TCP Socket
       │
┌──────▼───────┐
│    Server     │
└──────┬───────┘
       │
       │ TCP Socket
       │
┌──────▼───────┐
│   Client 2    │
└───────────────┘
```

The server manages client connections and facilitates communication between connected clients using TCP socket programming.

## Connection Details

| Parameter | Value     |
| --------- | --------- |
| Host      | 127.0.0.1 |
| Port      | 50000     |
| Protocol  | TCP       |
| Status    | Active    |

## Future Improvements

* Private messaging
* Group chat functionality
* Message timestamps
* File sharing
* User authentication
* Database integration
* End-to-end encryption
* Online/offline user status


Developed as a Python socket programming project.
