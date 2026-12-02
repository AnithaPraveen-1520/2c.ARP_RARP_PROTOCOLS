# 2c.SIMULATING ARP /RARP PROTOCOLS
## AIM
To write a python program for simulating ARP protocols using TCP.
## ALGORITHM:
## Client:
1. Start the program
2. Using socket connection is established between client and server.
3. Get the IP address to be converted into MAC address.
4. Send this IP address to server.
5. Server returns the MAC address to client.
## Server:
1. Start the program
2. Accept the socket which is created by the client.
3. Server maintains the table in which IP and corresponding MAC addresses are
stored.
4. Read the IP address which is send by the client.
5. Map the IP address with its MAC address and return the MAC address to client.

## PROGRAM - ARP
Developed By: Anitha P
Register Number : 212225040022
server.py
```
import socket

s = socket.socket()
s.bind(('localhost', 8000))
s.listen(5)

c, addr = s.accept()

address = {
    "165.165.80.80": "6A:08:AA:C2",
    "165.165.79.1": "8A:BC:E3:FA",
    "192.168.1.1": "00:1A:2B:3C:4D:01",
    "192.168.1.2": "00:1A:2B:3C:4D:02",
    "192.168.1.3": "00:1A:2B:3C:4D:03",
    "192.168.1.4": "00:1A:2B:3C:4D:04",
    "192.168.1.5": "00:1A:2B:3C:4D:05",
    "10.0.0.1": "AA:BB:CC:DD:EE:01",
    "10.0.0.2": "AA:BB:CC:DD:EE:02",
    "10.0.0.3": "AA:BB:CC:DD:EE:03"
}

while True:
    ip = c.recv(1024).decode()
    try:
        c.send(address[ip].encode())
    except KeyError:
        c.send("Not Found".encode())
```
client.py
```
import socket

s = socket.socket() 
s.connect(('localhost', 8000))

while True:
    ip = input("Enter logical Address : ")
    s.send(ip.encode())
    print("MAC Address", s.recv(1024).decode())
```
## OUPUT - ARP
<img width="1523" height="516" alt="image" src="https://github.com/user-attachments/assets/b2a57e6c-7a85-45f8-a3b0-71cf97b2de87" />

## PROGRAM - RARP
server.py
```
import socket

s = socket.socket()
s.bind(('localhost', 9000))
s.listen(5)

c, addr = s.accept()

address = {
    "6A:08:AA:C2": "192.168.1.100",
    "8A:BC:E3:FA": "192.168.1.99"
}

while True:
    mac = c.recv(1024).decode()
    try:
        c.send(address[mac].encode())
    except KeyError:
        c.send("Not Found".encode())
```
client.py
```
import socket

s = socket.socket()
s.connect(('localhost', 9000))

while True:
    mac = input("Enter MAC Address : ")
    s.send(mac.encode())
    print("Logical Address", s.recv(1024).decode())
```
## OUPUT -RARP
<img width="1483" height="397" alt="image" src="https://github.com/user-attachments/assets/7c76e614-b762-4c45-b6d4-c8da18e4e213" />

## RESULT
Thus, the python program for simulating ARP protocols using TCP was successfully 
executed.
