# 3b.CREATION FOR CHAT USING TCP SOCKETS
## AIM
To write a python program for creating Chat using TCP Sockets Links.
## ALGORITHM:
1. Import the necessary modules in python
2. Create a socket connection to using the socket module.
3. Send message to the client and receive the message from the client using the Socket module in
 server
4. Send and receive the message using the send function in socket.
## PROGRAM
Client.py
```
import socket
s=socket.socket()
s.connect(('localhost',6000))
while True:
    msg=input("Client > ")
    s.send(msg.encode())
    print("Server > ",s.recv(1024).decode())
```
server.py
```
import socket
s=socket.socket()
s.bind(('localhost',6000))
s.listen(5)
c,addr=s.accept()
while True:
    ClientMessage=c.recv(1024).decode()
    print("Client > ",ClientMessage)
    msg=input("Server > ")
    c.send(msg.encode())
```
## OUPUT
<img width="1917" height="1078" alt="Screenshot 2026-12-02 083713" src="https://github.com/user-attachments/assets/c7d556f0-1024-45a8-86b6-1af6cd49c82e" />

<img width="1916" height="1077" alt="Screenshot 2026-12-02 083732" src="https://github.com/user-attachments/assets/4d5830d1-1d22-44cb-b5c3-eaf24cd16da6" />



## RESULT
Thus, the python program for creating Chat using TCP Sockets Links was successfully 
created and executed.
