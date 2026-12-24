---
title: "Building a Linux Firewall Gateway with IPtables"
date: 2026-11-21 23:00:00 +0100
lab: "Network Security"
categories: [Labs, Network Security]
tags: [iptables, firewall, netfilter, linux, routing, ftp, icmp]
permalink: /posts/iptables-firewall-gateway/
description: "Turning a Linux box into a filtering gateway between two network segments with IPtables: routing, a default-deny policy, and targeted ICMP, FTP, and HTTP rules."
---

I built a Linux firewall gateway between two network segments using IPtables, the packet filtering tool tied to the Linux kernel's Netfilter framework. The goal was straightforward: turn a Linux host into a filtering router between two isolated subnets and tighten the policy step by step, moving from a wide-open default state down to explicit allow rules for only the required traffic.

I used a Kali Linux VM as the firewall with two interfaces: one on a NAT network representing the remote segment, and one on a host-only network representing the local segment. A machine named Server acts as the local client, while Victim acts as the remote host.

## IPtables and the Basics of Linux Filtering

Every packet handled by a Linux kernel passes through Netfilter hooks, which IPtables organizes into tables and chains. Here I worked solely inside the filter table, which handles packet filtering through three built-in chains:

- **INPUT** processes packets addressed to the firewall machine itself.
- **OUTPUT** processes packets generated locally by the firewall.
- **FORWARD** processes packets routed through the firewall between two interfaces without targeting it directly.

Because Kali sits between Server and Victim as a gateway, traffic crossing from one subnet to the other hits FORWARD, not INPUT or OUTPUT. Rules in a chain are evaluated top to bottom on a first-match basis; if a packet matches no rule, the chain's default policy applies. The three standard targets are ACCEPT (allow), DROP (silently discard), and REJECT (discard and send an error reply such as a TCP RST or ICMP unreachable back to the sender).

## Network Architecture and Addressing

| Machine | Role | Interface | IP address | Network type |
| --- | --- | --- | --- | --- |
| Kali | Firewall | eth0 | 172.16.237.128/24 | NAT (remote segment) |
| Kali | Firewall | eth1 | 192.168.1.4/24 | Host-only (local segment) |
| Server | Local | ens37 | 192.168.1.8/24 | Host-only |
| Victim | Remote | ens33 | 172.16.237.133/24 | NAT |

## Setting Up Network Connectivity

After assigning IP addresses to the three machines, traffic worked inside each individual subnet (Kali to Server on host-only, Kali to Victim on NAT), but pings between Victim and Server failed. A firewall cannot filter packets it never receives: without static routes telling each client where to send traffic destined for the opposite subnet, neither machine knew to use Kali as its gateway.

On Victim, I added a route toward the local segment through Kali's NAT interface:

```bash
sudo ip route add 192.168.1.0/24 via 172.16.237.128 dev ens33
```

![Static route added on Victim](/assets/img/posts/Labs/netsec/01-iptables-route-victime.png)
_Figure 1: Adding a static route on Victim toward the local network._

On Server, I added the mirror route toward the remote segment through Kali's host-only interface:

```bash
sudo ip route add 172.16.237.0/24 via 192.168.1.4 dev ens37
```

![Static route added on Server](/assets/img/posts/Labs/netsec/02-iptables-route-server.png)
_Figure 2: Adding a static route on Server toward the remote network._

Linux behaves as an end host by default and will not relay packets arriving on one interface out through another. I enabled kernel IPv4 forwarding on Kali:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

This runtime change resets on reboot unless persisted under /etc/sysctl.conf or a drop-in file inside /etc/sysctl.d/. The static routes added with ip route behave the same way.

![IP forwarding enabled on Kali](/assets/img/posts/Labs/netsec/03-iptables-ip-forward-kali.png)
_Figure 3: Enabling IP forwarding on Kali._

I then tested reachability from Victim to both Kali interfaces and to Server:

```bash
ping -c 2 172.16.237.128 && ping -c 2 192.168.1.4 && ping -c 2 192.168.1.8
```

All three succeeded, confirming two-way routing across the gateway before any filtering started.

![Successful connectivity test from Victim](/assets/img/posts/Labs/netsec/04-iptables-connectivity-test.png)
_Figure 4: Successful connectivity test from Victim to both Kali interfaces and Server._

## The Default IPtables Configuration

```bash
sudo iptables -t filter -L
```

![Default IPtables configuration on Kali](/assets/img/posts/Labs/netsec/05-iptables-default-rules.png)
_Figure 5: Default IPtables configuration on Kali._

All three built-in chains in the filter table default to ACCEPT, meaning Kali places no restriction on inbound, outbound, or forwarded traffic. INPUT and OUTPUT are empty. FORWARD, however, contains jump rules pointing to DOCKER-USER and DOCKER-FORWARD, custom chains added automatically by Docker to manage container networking. Docker plays no part in this lab, so those jumps do not affect traffic between Server and Victim, but spotting them is a useful reminder that real Linux hosts often carry rules inserted by other daemons.

Before locking anything down, I confirmed ICMP traffic flowed freely between both subnets and started the FTP service (vsFTPd) on Victim so I could observe the change once filtering took effect.

## Locking Down the Security Policy

### Flushing the Existing Rules

To start from a clean slate, I flushed the filter table:

```bash
sudo iptables -t filter -F
```

Checking with sudo iptables -t filter -L showed all three built-in chains empty, removing the jump rules to DOCKER-USER and DOCKER-FORWARD (note that -F clears rules inside chains without deleting empty user-defined chains themselves; deleting those requires -X).

![Filter table flushed](/assets/img/posts/Labs/netsec/06-iptables-filter-flushed.png)
_Figure 6: Filter table emptied after the flush command._

### Setting a Restrictive Default Policy

Following a default-deny posture, I switched all three chains to DROP:

```bash
sudo iptables -P INPUT DROP
sudo iptables -P OUTPUT DROP
sudo iptables -P FORWARD DROP
```

![Default policies set to DROP](/assets/img/posts/Labs/netsec/07-iptables-policy-drop.png)
_Figure 7: INPUT, OUTPUT, and FORWARD default policies set to DROP._

Default-deny prevents forgetting to block an unwanted service, because every allowed flow has to be named explicitly. Two practical caveats apply outside a console-managed lab:

- **Loopback traffic:** setting INPUT and OUTPUT to DROP without allowing the lo interface breaks local inter-process communication on the firewall itself. Any production host should permit loopback traffic early.
- **Remote lockout:** if you configure a gateway over SSH, add management allow rules before flipping INPUT and OUTPUT to DROP, not after.

On untrusted interfaces, DROP is generally preferred over REJECT because silent drops avoid confirming host liveness or port state, whereas REJECT can make internal troubleshooting faster by failing immediately instead of timing out.

### Confirming the Restrictive Policy's Effect

I retested from Server toward Victim. Pings received no reply:

```bash
ping -c 2 172.16.237.133
```

![Ping failure after DROP policy](/assets/img/posts/Labs/netsec/08-iptables-drop-ping-fail.png)
_Figure 8: Ping failure between Server and Victim after applying the DROP policy._

The FTP connection timed out:

```bash
ftp 172.16.237.133
```

![FTP connection failure after DROP policy](/assets/img/posts/Labs/netsec/09-iptables-drop-ftp-fail.png)
_Figure 9: FTP connection failure after applying the DROP policy._

The Telnet test failed the same way, timing out with no response.

![Telnet connection failure after DROP policy](/assets/img/posts/Labs/netsec/10-iptables-drop-telnet-fail.png)
_Figure 10: Telnet connection failure after applying the DROP policy._

All three tests confirm that FORWARD silently drops traffic between the two segments regardless of whether it uses ICMP or TCP.

## Allowing Specific Traffic

### ICMP

I wanted Server to be able to ping Victim while preventing Victim from initiating pings toward the local segment. I split the allow rules by ICMP message type and direction:

```bash
sudo iptables -A FORWARD -p icmp --icmp-type echo-request -s 192.168.1.8 -d 172.16.237.133 -j ACCEPT
sudo iptables -A FORWARD -p icmp --icmp-type echo-reply -s 172.16.237.133 -d 192.168.1.8 -j ACCEPT
```

The first rule permits echo-request packets from Server to Victim; the second permits echo-reply packets coming back. Without the return rule, the FORWARD DROP policy would block replies to an otherwise valid ping.

![IPtables rules allowing ping from Server to Victim](/assets/img/posts/Labs/netsec/11-iptables-icmp-rules.png)
_Figure 11: IPtables rules allowing ping from Server to Victim._

In practice, Netfilter's connection tracker can also match echo-reply packets as ESTABLISHED replies to an echo-request, and production gateways often permit select ICMP error types like destination-unreachable so Path MTU Discovery does not break. Writing both types explicitly keeps the directional intent clear here.

Testing from Server to Victim succeeded:

```bash
ping -c 2 172.16.237.133
```

![Successful ping from Server to Victim](/assets/img/posts/Labs/netsec/12-iptables-icmp-server-to-victime-ok.png)
_Figure 12: Successful ping from Server to Victim after allowing ICMP._

Testing from Victim to Server failed, confirming the remote segment cannot initiate echo-request probes into the local segment:

```bash
ping -c 2 192.168.1.8
```

![Ping failure from Victim to Server](/assets/img/posts/Labs/netsec/13-iptables-icmp-victime-to-server-fail.png)
_Figure 13: Ping failure from Victim to Server, as expected._

### FTP

FTP separates control traffic (TCP port 21) from data transfers. During the lab I added these rules to allow FTP from Server to Victim along with return traffic belonging to tracked connections:

```bash
sudo iptables -A FORWARD -p tcp -s 192.168.1.8 -d 172.16.237.133 --dport 21 -j ACCEPT
sudo iptables -A FORWARD -p tcp -s 192.168.1.8 -d 172.16.237.133 --dport 20 -j ACCEPT
sudo iptables -A FORWARD -p tcp -s 172.16.237.133 -d 192.168.1.8 -m state --state ESTABLISHED,RELATED -j ACCEPT
```

![IPtables rules allowing FTP from Server to Victim](/assets/img/posts/Labs/netsec/14-iptables-ftp-rules.png)
_Figure 14: IPtables rules allowing FTP from Server to Victim._

```bash
ftp 172.16.237.133
```

Victim's vsFTPd daemon answered and accepted authentication:

![Successful FTP connection](/assets/img/posts/Labs/netsec/15-iptables-ftp-ok.png)
_Figure 15: Successful FTP connection from Server to Victim after allowing it._

A technical correction is worth calling out on those rules. In active FTP, the client does not connect to destination port 20: after negotiating over port 21, the server opens the data connection from source port 20 (--sport 20) toward an ephemeral port on the client. That means the --dport 20 rule here is actually unused, and the connection succeeded because port 21 plus the ESTABLISHED return rule covered the control channel and login prompt. For actual directory listings or file transfers (ls, get), you need either passive mode (PASV) with an explicitly allowed ephemeral port range, or active mode with the nf_conntrack_ftp helper attached via the raw table's CT target (since modern Linux kernels disable automatic conntrack helper assignment by default). Also, -m conntrack --ctstate has replaced the older -m state --state syntax, though the legacy module still works as a compatibility wrapper. Finally, FTP sends credentials in cleartext, so SFTP or FTPS belongs in any non-lab deployment.

### HTTP

I added a rule allowing Server to reach TCP port 80 on Victim:

```bash
sudo iptables -A FORWARD -p tcp -s 192.168.1.8 -d 172.16.237.133 --dport 80 -j ACCEPT
```

Because the ESTABLISHED,RELATED rule added earlier for FTP did not restrict ports, return TCP traffic from Victim to Server already matched it. On a larger ruleset, placing a single ESTABLISHED,RELATED rule near the top of FORWARD in both directions is cleaner and faster, since most packets belong to existing connections and match right away.

![IPtables rule allowing HTTP from Server to Victim](/assets/img/posts/Labs/netsec/16-iptables-http-rule.png)
_Figure 16: IPtables rule allowing HTTP from Server to Victim._

My first Telnet attempt to port 80 returned Connection refused instead of timing out. That difference tells the whole story at the packet level: Server's SYN matched the FORWARD allow rule and reached Victim; because nothing was listening on port 80, Victim's TCP stack replied with a RST+ACK packet. Netfilter classified that reply against the tracked connection as ESTABLISHED, so Kali's return rule let it through to Server. Had the firewall dropped either direction, Telnet would have hung until timeout.

I started a minimal Python HTTP server on Victim:

```bash
sudo python3 -m http.server 80
```

and retried from Server:

```bash
telnet 172.16.237.133 80
```

This time the TCP handshake completed cleanly.

![Successful HTTP connection](/assets/img/posts/Labs/netsec/17-iptables-http-ok.png)
_Figure 17: Successful HTTP connection after starting the Python server and allowing the rule._

## Saving and Restoring the Configuration

IPtables rules live in kernel memory and vanish on reboot. I dumped the active ruleset (including policies and allow rules) to disk:

```bash
sudo iptables-save > ~/iptables-rules.save
```

![IPtables configuration saved to a file](/assets/img/posts/Labs/netsec/18-iptables-save.png)
_Figure 18: Saving the IPtables configuration to a file._

Without netfilter-persistent installed by default on Kali, I approximated a reset by flushing the filter table:

```bash
sudo iptables -F
sudo iptables -t filter -L
```

One nuance matters here: -F deletes every rule while leaving the chain policies on DROP, whereas a real reboot wipes the rules and resets chain policies back to ACCEPT.

![Filter table flushed, simulating a reboot](/assets/img/posts/Labs/netsec/19-iptables-flush-simulate-reboot.png)
_Figure 19: Filter table emptied to verify restoration._

Restoring from the saved file brought back the full ruleset:

```bash
sudo iptables-restore < ~/iptables-rules.save
sudo iptables -t filter -L
```

Because iptables-save writes the chain policy lines alongside the rules, iptables-restore reapplies both the DROP policies and every allow rule in one shot.

![IPtables configuration restored](/assets/img/posts/Labs/netsec/20-iptables-restore.png)
_Figure 20: IPtables configuration restored after iptables-restore._

For automatic persistence on boot in Debian-based environments, installing iptables-persistent (providing netfilter-persistent) loads saved rules at startup. Modern Linux distributions have also shifted toward nftables as the native Netfilter frontend, which keeps the same kernel hook model with a cleaner syntax and atomic rule updates.

## Takeaways

Building the gateway in layers made the boundary between routing and filtering clear. Fixing static routes and IP forwarding came before any rule could matter, and locking INPUT, OUTPUT, and FORWARD to DROP immediately showed how every service dependency surfaces the moment default-deny is enabled.

The sharpest lessons came from the quirks rather than the happy path: catching that active FTP uses source port 20 rather than destination port 20 (and relies on conntrack helpers for real data transfers), reading a Connection refused RST reply as proof the packet cleared the firewall, and remembering that neither IP forwarding nor IPtables rules survive a reboot unless explicitly persisted.
