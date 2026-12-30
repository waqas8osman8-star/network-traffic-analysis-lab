# Network Traffic Analysis Lab

I built this in my own VMware lab on a NAT network. Windows VM 192.168.110.129, Ubuntu VM 192.168.110.128. I captured traffic with Wireshark on the Windows VM, generated each type of traffic myself, then filtered and read the packets. AI helped me plan the lab and write it up, I ran every command and took every screenshot myself.

Evidence doc: https://docs.google.com/document/d/1wdc3hIVkGC_T7Z4ENGQ-Nxr4zcSp8hkDC45KBA3LFhQ/edit

## What I did, screenshot by screenshot

Screenshot 1, Wireshark open: I installed Wireshark on my Windows VM with Npcap, opened it, and selected Ethernet0 to capture.

![Screenshot 1](01-wireshark-open.png)

Screenshot 2, normal DNS: I ran nslookup in Windows PowerShell, then used the filter dns. My Windows VM sent a query to 192.168.110.2 on port 53 and got IP addresses back. Short readable query, short readable answer. That is normal DNS.

![Screenshot 2](02-normal-dns.png)

Screenshot 3, HTTP request: On Ubuntu I ran python3 -m http.server 8080. On Windows I ran Invoke-WebRequest http://192.168.110.128:8080, filter http.request. The packet is GET / HTTP/1.1 and I could read the Host and User-Agent in plain text because HTTP is not encrypted.

![Screenshot 3](03-http-request.png)

Screenshot 4, SSH connection: I ran ssh waqas@192.168.110.128, filter tcp.port == 22. The session shows on port 22 but the content is encrypted and unreadable.

![Screenshot 4](04-ssh-connection.png)

Screenshot 5, TLS: I opened https://example.com, filter tls.handshake. I could see the Client Hello and server name in the handshake, then Application Data after that, encrypted. That is what changes when traffic is encrypted.

![Screenshot 5](05-tls-encrypted.png)

Screenshot 6, port scan: On Ubuntu I ran sudo nmap -sS 192.168.110.129, filter ip.src == 192.168.110.128 and tcp.flags.syn == 1. Many SYN packets to many ports in a short time is a port scan pattern.

![Screenshot 6](06-port-scan.png)

Screenshot 7, beaconing: Ubuntu python3 -m http.server 8080, Windows loop sending Invoke-WebRequest to /beacon?id=lab01 every 30 seconds, 3 times, filter http.request.uri contains "beacon". The Delta column shows about 30 seconds between requests. The 404 is expected, there is no beacon file, the request is the check-in.

![Screenshot 7](07-beaconing.png)

Screenshot 8, DNS exfiltration simulation: I ran nslookup aGVsbG8td29ybGQtdGVzdA.example.com, filter dns.qry.name contains example. The long encoded-looking subdomain shows in the queries with No such name responses. That is how data can be hidden in DNS, and it stands out next to normal DNS.

![Screenshot 8](08-dns-exfiltration-simulation.png)

## Filters I used
- dns
- http.request
- tcp.port == 22
- tls.handshake
- ip.src == 192.168.110.128 and tcp.flags.syn == 1
- http.request.uri contains "beacon"
- dns.qry.name contains example

## What I learned
Normal traffic has a baseline. DNS is short and readable, HTTP is fully readable, SSH and TLS hide the content but still show timing, ports, and handshake details. A scan, a beacon, and a long DNS subdomain each break the baseline in a different way, and the filter is how you pull that pattern out of thousands of packets.
