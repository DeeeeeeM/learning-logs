Network-Based Vulnerabilities

Windows Name Resolution and SMB Attacks

LLMNR Local Link Multicas Name Resolution are based on the DNS formats allow hosts on the local link perform name resolution, works the same as DNS but performed locally.

NetBIOS Network Basic INput / Output System provides devices / services in the network to identify each other.

NetBIOS provides three different services:

NetBIOS Name Service (NetBIOS-NS) - Legacy neworking protocal, translates devices/services names into IP adresses in LAN

Datagram Service (NetBIOS-DGM) - Transmits a message announcing "I am online" in an UDP message packet ported into 138 to the local subnet

Session Service (NetBIOS-SSN) - enables a session between two computers for file sharing and printer access using a three way handshake tcp port 139

Vulnerabilities:
LLMNR/NBT-NS Poisoning
happens when an attacker on a local network pretends to be another computer to trick a victim into authenticating with them.

1. The victim sends a name resolution request using LLMNR
2. Attacker then falsely claims to be the service (e.g. the printer)
3. If the resource requires authentication, the victim may send a NTLM challenge-reponse data to the attacker.
4. Attacker captures the data
	1. usernames
	2. NTLMv2 hashed passwords

Tools for this: NBNSpoof, Metasploit, and Responder. Metasploit

SMB Exploits exploit-db.com
searchsploit 

Scanning for SMB Vulnerabilities with enum4linux
nmap -sN 172.17.0.0/24 
sudo su
enum4linux
-U find configured users
-S get a list of file shares
-G get a list of the groups and their members
-P list the password policies
-r, 
-o, 
-n,
-i get a list of printers
-a

Relative Identifier (RID) - Uniquely identifies a user, group, system, or domain.
Security Identifier (SID) -  Uniquely identifies users and groups within the local domain. Globally unique so can also work between domains.
Domain Controller (DC) - Domain controller is a server that manages network and identity security requests. It authenticates users and determines whether the users are allowed to access IT resources in the domain.
Lightweight Directory Access Protocol (LDAP) - a directory access protocol that enables services and clients that use LDAP naming services to communicate.
Workgroup - a group of standalone computers that are independently administered.

After scanning, use smbclient
smbclient -L //172.17.0.2/
-L command to list the shares on the target host.

connect to the folder
smbclient //172.17.0.2/tmp

use put to add files in the smb server
and get to get files in the smb server 


DNS Cache Poisoning

involves the manipulation of the DNS resolver cache through the injection of corrupted DNS data. The attacker pretends to be the DNS the victim wants to access

Where is theartofhacking.org?It is at 10.2.3.4!!!SwitchVictim

Step 1. The attacker corrupts the data of the DNS server cache to impersonate the website theartofhacking.org. Before the attacker executes the DNS poisoning attack, the DNS server successfully resolves the IP address of the theartofhacking.org to the correct address (104.27.176.154) by using the nslookup command, 

Step 2. After the attacker executes the DNS poisoning attack, the DNS server resolves the theartofhacking.org to the IP address of the attacker’s system (10.2.3.4)


Simple Network Management Protocol (SNMP) Exploits

A common SNMP attack involves an attacker enumerating SNMP services and then checking for configured default SNMP passwords.

SNMP-related NSE scripts
/usr/share/nmap/scripts# ls -1 snmp*


SMTP Exploits
Attackers may leverage insecure SMTP servers to send spam and conduct phishing and other email-based attacks. SMTP is a server-to-server protocol, which is different from client/server protocols such as POP3 or IMAP.

SMTP open relay is the term used for an email server that accepts and relays (that is, sends) emails from any user. It is possible to abuse these configurations to send spoofed emails, spam, phishing, and other email-related scams. Nmap has an NSE script to test for open relay configurations. The details about the script are available at https://svn.nmap.org/nmap/scripts/smtp-open-relay.nse

Useful SMTP Commands  for performing a security evaluation of an email server:

smtp-user-enum
HELO: Used to initiate an SMTP conversation with an email server. The command is followed by an IP address or a domain name (for example, HELO 10.1.2.14 ).
EHLO: Used to initiate a conversation with an Extended SMTP (ESMTP) server. This command is used in the same way as the HELO command.
STARTTLS: Used to start a Transport Layer Security (TLS) connection to an email server.
RCPT: Used to denote the email address of the recipient.
DATA: Used to initiate the transfer of the contents of an email message.
RSET: Used to reset (cancel) an email transaction.
MAIL: Used to denote the email address of the sender.
QUIT: Used to close a connection.
HELP: Used to display a help menu (if available).
AUTH: Used to authenticate a client to the server.
VRFY: Used to verify whether a user’s email mailbox exists.
EXPN: Used to request, or expand, a mailing list on the remote server.

smtp-user-enum tool is used to automate these information-gathering steps.
Usage: smtp-user-enum [options] ( -u username | -U file-of-usernames )
( -t host | -T file-of-targets )

Using searchsploit to Find Known SMTP Exploits
searchsploit smtp

FTP Exploits 

The legacy FTP protocol doesn’t use encryption or perform any kind of integrity validation. Use stronger algorithms such as AES

FTP Anonymous Login Verification Using Metasploit
use auxiliary/scanner/ftp/anonymous
set RHOSTS 172.16.20.136
exploit

 best practices for mitigating FTP server abuse and attacks:

Use strong passwords and multifactor authentication. A best practice is to use good credential management and strong passwords. When possible, use two-factor authentication for any critical service or server.
Implement file and folder security, making sure that users have access to only the files they are entitled to access.
Use encryption at rest – that is, encrypt all files stored in the FTP server.
Lock down administration accounts. You should restrict administrator privileges to a limited number of users and require them to use multifactor authentication. In addition, do not use common administrator usernames such as root or admin.
Keep the FTPS or SFTP server software up-to-date.
Use the U.S. government FIPS 140-2 validated encryption ciphers for general guidance on what encryption algorithms to use.
Keep any back-end databases on a different server than the FTP server.
Require re-authentication of inactive sessions.


Pass-the-Hash Attacks

Windows store passwords as hashes in a file called the Security Accounts Manager (SAM) file.
Microsoft also has a suite of security protocols for authentication, called this New Technology LAN Manager (NTLM).

Because password hashes cannot be reversed, instead of trying to figure out what the user’s password is, an attacker can just use a password hash collected from a compromised system and then use the same hash to log in to another client or server system. 

Kerberos and LDAP-Based Attacks
Kerberos is an authentication protocol defined in RFC 4120 that has been used by Windows for a number of years. 
Client
Server
Key distribution center (KDC), including the authentication server and the ticket-granting server

Step 1. The client sends a request to the authentication server within the KDC.

Step 2. The authentication server sends a session key and a ticket-granting ticket (TGT) that is used to verify the client’s identity.

Step 3. The client sends the TGT to the ticket-granting server.

Step 4. The ticket-granting server generates and sends a ticket to the client.

Step 5. The client presents the ticket to the server.

Step 6. The server grants access to the client.

One of the most common attacks is the Kerberos golden ticket attack. An attacker can manipulate Kerberos tickets based on available hashes by compromising a vulnerable system and obtaining the local user credentials and password hashes. If the system is connected to a domain, the attacker can identify a Kerberos TGT (KRBTGT) password hash to get the golden ticket.

mpire is a popular tool that can be used to perform golden ticket and many other types of attacks. https://github.com/BC-SECURITY/Empire. 
(Empire) > use module powershell/credentials/mimikatz/golden_ticket


Kerberoasting a post-exploitation activity that is used by an attacker to extract service account credential hashes from Active Directory for offline cracking. 

On-Path Attacks is an attacker that places himself or herself in-line between two devices or individuals that are communicating in order to eavesdrop (that is, steal sensitive data) or manipulate the data being transferred (such as by performing data corruption or data modification). 

ARP cache poisoning can target hosts, switches, and routers connected to a Layer 2 network by poisoning the ARP caches of systems connected to the subnet and intercepting traffic intended for other hosts on the subnet. 

Media Access Control (MAC) spoofing is an attack in which a threat actor impersonates the MAC address of another device (typically an infrastructure device such as a router). The MAC address is typically a hard-coded address on a network interface controller. In virtual environments, the MAC address could be a virtual address (that is, not assigned to a physical adapter). An attacker could spoof the MAC address of physical or virtual systems to either circumvent access control measures or perform an on-path attack.

Another example of a Layer 2 on-path attack involves placing a switch in the network and manipulating Spanning Tree Protocol (STP) to make it the root switch. This type of attack can allow an attacker to see any traffic that needs to be sent through the root switch.

An attacker can carry out an on-path attack at Layer 3 by placing a rogue router on the network and then tricking the other routers into believing that this new router has a better path than other routers. It is also possible to perform an on-path attack by compromising the victim’s system and installing malware that can intercept the packets sent by the victim. The malware can capture packets before they are encrypted if the victim is using SSL/TLS/HTTPS or any other mechanism. An attack tool called SSLStrip uses on-path functionality to transparently look at HTTPS traffic, hijack it, and return non-encrypted HTTP links to the user in response. This tool was created by a security researcher called Moxie Marlinspike. You can download the tool from https://github.com/moxie0/sslstrip.

The following are some additional Layer 2 security best practices for securing your infrastructure:

Select an unused VLAN (other than VLAN 1) and use it as the native VLAN for all your trunks. Do not use this native VLAN for any of your enabled access ports. Avoid using VLAN 1 anywhere because it is the default.
Administratively configure switch ports as access ports so that users cannot negotiate a trunk; also disable the negotiation of trunking (that is, do not allow Dynamic Trunking Protocol [DTP]).
Limit the number of MAC addresses learned on a given port by using the port security feature.
Control Spanning Tree to stop users or unknown devices from manipulating it. You can do so by using the BPDU Guard and Root Guard features.
Turn off Cisco Discovery Protocol (CDP) on ports facing untrusted or unknown networks that do not require CDP for anything positive. (CDP operates at Layer 2 and might provide attackers information you would rather not disclose.)
On a new switch, shut down all ports and assign them to a VLAN that is not used for anything other than a parking lot. Then bring up the ports and assign correct VLANs as the ports are allocated and needed.
Use Root Guard to control which ports are not allowed to become root ports to remote switches.
Use DAI.
Use IP Source Guard to prevent spoofing of Layer 3 information by hosts.
Implement 802.1X when possible to authenticate and authorize users before allowing them to communicate to the rest of the network.
Use Dynamic Host Configuration Protocol (DHCP) snooping to prevent rogue DHCP servers from impacting the network.
Use storm control to limit the amount of broadcast or multicast traffic flowing through a switch. An attacker could perform a packet storm (or broadcast storm) attack to cause a DoS condition. The attacker does this by sending excessive transmissions of IP packets (often broadcast traffic) in a network.
Deploy access control lists (ACLs), such as Layer 3 and Layer 2 ACLs, for traffic control and policy enforcement.

downgrade attack, an attacker forces a system to favor a weak encryption protocol or hashing algorithm that may be susceptible to other vulnerabilities.

Padding Oracle on Downgraded Legacy Encryption (POODLE) vulnerability in OpenSSL, which allowed the attacker to negotiate the use of a lower version of TLS between the client and server. Y https://www.cisa.gov/news-events/alerts/2014/10/17/ssl-30-protocol-vulnerability-and-poodle-attack.

On-Path Attacks with Ettercap

ettercap -G

The Ettercap GUI opens in a new window. You are sniffing traffic on an internal, virtual network. The default setup is to scan using interface eth0. Change the sniffing interface to br-internal, which is the interface that is configured on the 10.6.6.0/24 virtual network, by changing the value in the Setup > Primary Interface dropdown.
Click the checkbox icon at the top right of the Ettercap screen to continue. A message appears at the bottom of the screen indicating that Unified sniffing has started.

Select the Target Devices.
In the Ettercap GUI window, open the Hosts List window by clicking the Ettercap menu (three dots icon). Select the Hosts entry and then Hosts List. Click the Scan for Hosts icon (magnifying glass) at top left in the menu bar. A list of the hosts that were discovered on the 10.6.6.0/24 network appears in the Host List window.

At least one of the MAC addresses should be familiar.

Define the source and destination devices for the attack. To do so, click the IP address 10.6.6.23 in the window to highlight the target user host. Click the Add to Target 1 button at the bottom of the Host List window. This defines the user’s host as Target 1.
Click the IP address of the destination web server at 10.6.6.13 to highlight the line. Click the Add to Target 2 button at the bottom of the host window.
Any IP/MAC address specified as a Target 1 will have all its traffic diverted through the attacking computer that is running Ettercap. In this lab, the attacking computer is the Kali Linux machine at 
10.6.6.1. All other computers on the subnet, other than the targets, will communicate normally.

Click the MITM icon on the menu bar (the first circular icon on top right). Select ARP Poisoning… from the dropdown menu. Verify that Sniff remote connections is selected. Click OK.
The MITM exploit is started. If sniffing does not start immediately, click the Start option (play button) at left in the top menu.

Perform the ARP spoofing attack.

sudo ettercap -T -q -i br-internal --write mitm-saved.pcap --mitm arp /10.6.6.23// /10.6.6.13//

Open Wireshark to view the Saved PCAP file.
wireshark mitm-saved.pcap

Route Manipulation Attacks
 Border Gateway Protocol (BGP) is a dynamic routing protocol used to route Internet traffic. An attacker can launch a BGP hijacking attack by configuring or compromising an edge router to announce prefixes that have not been assigned to his or her organization. If the malicious announcement contains a route that is more specific than the legitimate advertisement or that presents a shorter path, the victim’s traffic could be redirected to the attacker. 
Legitimate route: A network announces that it can deliver traffic to a particular IP address range.

Fake announcement: An attacker configures a router to falsely announce that the same range—or a more specific part of it—can be reached through their network.
Routers select a route: Other networks may prefer the malicious route based on routing rules.
Traffic gets redirected: Some traffic intended for the legitimate network may travel through the attacker's network, potentially allowing interception or causing disruption.

DoS and DDoS Attacks

Direct DoS Attacks
A direct DoS attack occurs when the source of the attack generates the packets, regardless of protocol, application, and so on, that are sent directly to the victim of the attack. 

the attacker launches a direct DoS attack to a web server (the victim) by sending numerous TCP SYN packets. This type of attack is aimed at flooding the victim with an overwhelming number of packets in order to oversaturate its connection bandwidth or deplete the target’s system resources. 

Botnet a collection of compromised machines that the attacker can manipulate from a command and control (CnC, or C2) system to participate in a DDoS attack, send spam emails, and perform other illicit activities.

Amplification DDoS Attacks
 a form of reflected DoS attack in which the response traffic (sent by the unwitting participant) is made up of packets that are much larger than those that were initially sent by the attacker (spoofing the victim). 

Network Access Control (NAC) Bypass

NAC is a technology that is designed to interrogate endpoints before joining a wired or wireless network. It is typically used in conjunction with 802.1X for identity management and enforcement. In short, a network access switch or wireless access point (AP) can be configured to authenticate end users and perform a security posture assessment of the endpoint device to enforce policy.

An attacker could easily spoof an authorized MAC address (in a process called MAC address spoofing ) and bypass a NAC configuration. For example, it is possible to spoof the MAC address of an IP phone and use it to connect to a network. This is because a port for which MAC auth bypass is enabled can be dynamically enabled or disabled based on the MAC address of the device that connects to it. Figure 5-11 illustrates this scenario.

VLAN Hopping
VLAN hopping is an attack that attempts to access traffic in a VLAN that the attacker's device should not normally be able to access.

VLAN (Virtual Local Area Network) divides a physical network into separate logical networks.

Even if several computers connect to the same physical switch, VLANs can separate them into different Layer 2 broadcast domains.

Access port

Connects an endpoint, such as a PC or printer, to one assigned VLAN. The switch normally sends and receives untagged Ethernet frames on that port.

Trunk port

Carries traffic for multiple VLANs between network devices. 802.1Q tags identify the VLAN to which each frame belongs.

The attacker makes their computer imitate a switch and attempts to negotiate a trunk connection.

If the switch accepts the negotiation and establishes an improperly secured trunk, the attacker may be able to send and receive tagged traffic for other VLANs.

Defense:
- Configure endpoint ports explicitly as access ports.
- Disable trunk negotiation on those ports.
- Allow only necessary VLANs on trunk links.
- Avoid using VLAN 1 for regular user traffic and avoid using it as the native VLAN where possible.

Double tagging
The attacker creates an Ethernet frame containing two 802.1Q VLAN tags:
- Outer tag: Identifies the attacker's VLAN.
- Inner tag: Identifies the target VLAN.
The attack can work under specific conditions, especially when the attacker’s VLAN matches the trunk's native VLAN and the switches handle the tags as expected.

How to prevent VLAN hopping
Remember these key practices:
- Disable unused ports and assign them to an unused parking VLAN.
- Configure access ports explicitly instead of allowing them to negotiate trunks.
- Restrict allowed VLANs on trunk links to only those required.
- Use a dedicated native VLAN that is not used for normal endpoint traffic.
- Avoid VLAN 1 for regular users and management traffic.
- Use Layer 3 access controls to restrict communication between VLANs.

 DHCP Starvation Attacks and Rogue DHCP Servers
If the DHCP server responds to all these fake DHCP REQUEST messages, available IP addresses in the DHCP server scope are depleted within a few minutes or seconds. After the available number of IP addresses in the DHCP server is depleted, the attacker can then set up a rogue DHCP server and respond to new DHCP requests from network DHCP clients

The attacker sets up a rogue DHCP server to launch a DHCP spoofing attack. The attacker can set the IP address of the default gateway and DNS server to itself so that it can intercept the traffic from the network hosts.

DHCP Starvation Attack
Goal: Exhaust the available IP addresses in the legitimate DHCP server's address pool.
2. The attacker sends many DHCP requests using fake MAC addresses.
3. The DHCP server assigns IP addresses to those fake clients.
4. The available IP addresses run out.
5. Legitimate devices may be unable to obtain an IP address and connect to the network.

Rogue DHCP Server Attack
Goal: Trick network devices into using the attacker's DHCP server.
1. After creating a DHCP starvation condition, the attacker introduces a rogue DHCP server.
2. The rogue server responds to clients requesting network configuration.
3. It provides an IP address and potentially malicious settings, such as the attacker's IP address as the default gateway or DNS server.
4. If clients accept those settings, the attacker may be able to redirect or intercept their traffic.

Setting Up a Rogue DHCP Server in Yersenia


An evil twin attack is a cybersecurity threat where a hacker sets up a fraudulent Wi-Fi access point that mimics a legitimate network (matching the same SSID name and sometimes the BSSID or security settings) to trick devices into connecting.

Disassociation (or Deauthentication) Attacks

An attacker can cause legitimate wireless clients to deauthenticate from legitimate wireless APs or wireless routers to either perform a DoS condition or to make those clients connect to an evil twin.

Preferred Network List Attacks

It is possible for attackers to listen to these client requests and impersonate the wireless networks in order to make the clients connect to the attackers’ wireless devices and eavesdrop on their conversation or manipulate their communication.

Wireless Signal Jamming and Interference

an attacker basically generates random noise on the frequencies that wireless networks use. With the appropriate tools and wireless adapters that support packet injection, an attacker can cause legitimate clients to disconnect from wireless infrastructure devices.

War Driving

 use to find wireless access points wherever they might be. By just driving (or walking) around, an attacker can obtain a significant amount of information over a very short period of time.


Initialization Vector (IV) Attacks and Unsecured Wireless Protocols

Unsecured or legacy wireless protocols—most notably Wired Equivalent Privacy (WEP)—suffered from critical flaws related to how they implemented IVs:
• Small 24-Bit Size: WEP used a tiny 24-bit IV, which only allowed for about 16 million possible combinations.
• Frequent Reuse & Collisions: Because of the small number of iterations, busy wireless networks recycled IVs quickly. When two different packets were encrypted using the same IV and key, an attacker could compare the ciphertexts to deduce the underlying keystream and break the WEP key.
• Weak IVs: Certain generated IVs in the RC4 implementation had mathematical weaknesses that allowed automated tools to crack the shared WEP key within minutes by capturing enough network traffic

Attacks Against WPA

Step 1. An attacker monitors the Wi-Fi network and finds wireless clients connected to the corp-net SSID.

Step 2. The attacker sends DeAuth packets to deauthenticate the wireless client.

Step 3. The attacker captures the WPA four-way handshake and cracks the WPA PSK. (It is possible to use word lists and tools such as Aircrack-ng to perform this attack.)

. The attacker uses Airmon-ng


KRACK Attacks

a security vulnerability in the WPA2 Wi-Fi protocol that allows attackers in physical proximity to intercept and decrypt traffic between devices and Wi-Fi access points.

• The Four-Way Handshake: When a device connects to a WPA2 Wi-Fi network, it completes a 4-step handshake to generate a fresh encryption key.
• Manipulating Step 3: The attacker intercepts or forces a retransmission of the 3rd step of the handshake.
• Reinstalling the Key: This tricks the device into reinstalling the encryption key and resetting critical counters (nonces).
• Decrypting Data: Reusing the same key and nonce allows the attacker to read, decrypt, or forge packets (such as traffic on Linux and Android devices where keys can be reset to all-zeros)

WPA3 Vulnerabilities

e “dragonfly handshake” that uses Extensible Authentication Protocol (EAP) for authentication. Several vulnerabilities can allow an attacker to perform different side-channel attacks, downgrade attacks, and DoS conditions. Several of these vulnerabilities were found by security researcher Mathy Vanhoef.

FragAttacks (which stands for fragmentation and aggregation attacks) is another type of vulnerability that can allow an attacker to exploit WPA3.

Wi-Fi Protected Setup (WPS) PIN Attacks

 a protocol that simplifies the deployment of wireless networks. It is implemented so that users can simply generate a WPA PSK with little interaction with a wireless device. Typically, a PIN printed on the outside of the wireless device or in the box that came with it is used to provision the wireless device. Most implementations do not care if you incorrectly attempt millions of PIN combinations in a row, which means these devices are susceptible to brute-force attacks.

KARMA Attacks

an on-path attack that involves creating a rogue AP and allowing an attacker to intercept wireless traffic. 

Fragmentation Attacks

Wireless fragmentation attacks can be launched against WEP-configured devices. These attacks do not recover the WEP key itself but can use the PRGA to generate packets with tools such as Packetforge-ng (which is part of the Aircrack-ng suite of tools) to perform wireless injection attacks. 


Credential Harvesting
Credential harvesting is an attack that involves obtaining or compromising user credentials.

Preferred Network List (PNL) attacks involve attackers listening to client requests and impersonating the wireless networks to
intercept communication. Wireless signal jamming and interference involve attackers causing disruption or denial of service
(DoS) on wireless networks. War driving and war flying involve attackers searching for wireless networks while driving or flying
by in order to exploit them.

Initialization Vector (IV) attacks involve exploiting vulnerabilities in older protocols like WEP. Attacks against WEP are possible
due to weak encryption methods, while attacks against WPA and WPA2 involve capturing the four-way handshake and brute-
forcing the PSK. WPA3 addresses many of these vulnerabilities, but is not completely immune to attacks such as side-channel
attacks, downgrade attacks, and DoS conditions. Wi-Fi Protected Setup (WPS) PIN attacks involve brute-forcing the PIN used
to provision the wireless device. Tools like Reaver can be used to execute WPS attacks.

KARMA (karma attacks radio machines automatically) is an on-path attack where a rogue access point (AP) intercepts wireless
traffic from radio machines like mobile devices and laptops.

Fragmentation attacks target WEP-configured devices to acquire 1500 bytes of pseudo-random generation algorithm (PRGA)
elements, allowing attackers to generate packets for wireless injection attacks.

Credential harvesting involves obtaining or compromising user credentials through methods like phishing attacks, or by
impersonating a wireless AP or a captive portal.

Bluejacking sends unsolicited messages to victims via Bluetooth, while Bluesnarfing accesses unauthorized information from a
Bluetooth-enabled device.

Bluetooth Low Energy (BLE) are typically targeted at Internet of Things (loT) devices that use BLE for communication. These
devices are susceptible to on-path attacks, with attackers modifying BLE messages or launching DoS attacks.

Radio-Frequency Identification (RFID) technology is used to identify and track tags holding electronically stored information.
Common attacks include silently stealing RFID information, cloning RFID tags, implanting skimmers, and performing NFC
amplification attacks.

Password spraying is a type of credential attack where an attacker brute-forces logins using a list of usernames with default
passwords.

Exploit chaining are sophisticated attacks that leverage multiple vulnerabilities, where an attacker chains exploits against known
or zero-day vulnerabilities to compromise systems and steal, modify, or corrupt data.