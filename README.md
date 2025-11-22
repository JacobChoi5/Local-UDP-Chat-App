# Local UDP Chat App

Android app for peer-to-peer messaging over UDP on a local network. Messages transmitted using UDP datagrams, handled by a background Android Service with separate sender and listener threads. Demonstrates low-level networking, local port forwarding, and asynchronous packet handling. Project developed for CS522 Mobile Systems and Applications.

### Overview

The Local UDP Chat App allows two or more Android devices (or emulators) to exchange messages directly using UDP datagrams. A bound Android Service manages:

* UDP socket I/O
* A background listener thread for incoming packets
* A background sender thread for outbound packets
* Local persistence of messages and peers

The UI binds to this service to send messages and automatically update when new packets arrive.

## Features

* Peer-to-peer messaging over UDP
* Background service for sending and receiving datagrams
* Message storage via Room database
* Automatic UI updates using LiveData and ViewModel
* Support for multiple devices or emulators through configurable destination ports

### Local Network Behavior

* Messages stay entirely within the LAN or emulator routing
* No REST APIs, no TCP, and no cloud services
* Demonstrates manual port forwarding and direct datagram handling

### Port Forwarding (Required for Emulator Testing)

For emulator 5554:

```
telnet localhost 5554
auth <token>
redir add udp:6666:6666
quit
```

For emulator 5556:

```
telnet localhost 5556
auth <token>
redir add udp:6667:6666
quit
```

Configure device 1 to send to host port 6667,
and device 2 to send to host port 6666.

## Usage

1. Register a username.
2. Open the send dialog and enter your message.
3. Specify the destination port of the target device.
4. Messages will appear on both devices once forwarding is configured.
