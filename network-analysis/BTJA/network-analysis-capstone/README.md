# Blue Team Junior Analyst - BTJA - Security Blue Team - Centro
## Network Analysis - Final Challenge

An insider has connected his laptop to a unused port on a corporate switch.

### 1. What is the MAC address of the attacker?

The attacker is using the 08:00:27:3d:27:5d MAC address. This can be observerd looking at the fist packet which is a ARP request.

![Question 1](images/1.png)

### 2. What is the type of attack which is taking place that allows the attacker to listen in on conversations between the central server and another host?

A **Man-in-the-Middle (MITM) attack** using ARP spoofing.

Multiple ARP requests have been observed from the MAC address `08:00:27:3d:27:5d`. This host also sends forged ARP replies approximately every two seconds.

The attacker sends forged ARP replies to `08:00:27:10:b8:d0` (`192.168.56.103`), claiming that the IP address `192.168.56.1` belongs to the attacker's MAC address.

![ARP Spoofing](images/arp-spoofing-1.png)

Similarly, the attacker sends forged ARP replies to `0a:00:27:00:00:00` (`192.168.56.1`), claiming that the IP address `192.168.56.103` belongs to the attacker's MAC address.

![ARP Spoofing](images/arp-spoofing-2.png)

### 3. What is the file which was downloaded from the central server?


The downloaded file via FTP is `Alevis_Employee_Information_Chart.csv`. In packet 615 the client requests the file using RETR (retrieve), in packet 619 the server answers with FTP code 125 and in packet 621 server answers with code 226 `transfer complete`.

![Ftp stream](images/ftp-stream.png)

### 4. What department does Borden Danilevich work in?

Borden Danilevich works in Sales. 

![Alevis_Employee_Information_Chart](images/Borden.png)

### 5. What is the SSH password of the Domain Administrator?

The password is gMR<4eXf]e6W

![Domain](images/admin.png)

## Conclusion

This exercise has provided an opportunity to investigate a Man-in-the-Middle (MITM) attack based on ARP spoofing, using Wireshark to analyze network traffic and identify the techniques used by the attacker.

By examining ARP packets, TCP connections, FTP traffic and the transferred file, I was able to reconstruct the attacker's activity and identify sensitive information exposed during the communication.

This practical exercise has reinforced my understanding of network protocols, packet analysis and the importance of detecting suspicious network activity from a Blue Team perspective.
