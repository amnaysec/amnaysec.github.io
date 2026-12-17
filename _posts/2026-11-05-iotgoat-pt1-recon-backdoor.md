---
title: "IoTGoat Penetration Testing, Part 1: Reconnaissance and Backdoor Discovery"
date: 2026-11-05 14:00:00 +0100
lab: "IoT Labs"
categories: [Labs, IoT Security]
tags: [iotgoat, openwrt, nmap, pentesting, owasp]
permalink: /posts/lab-iotgoat-penetration-testing-part-1/
description: "Setting up an isolated IoTGoat lab, scanning it with Nmap, and identifying an unauthenticated backdoor service on TCP port 5515."
---

## Introduction

With the growing number of connected devices, embedded systems now occupy an increasingly important place in digital infrastructures. Their connectivity and the exposure of their network services, however, can introduce vulnerabilities that an attacker could exploit.

In this lab, I worked on a penetration testing workshop focused on connected devices, using **IoTGoat**, a deliberately vulnerable platform developed for educational purposes by OWASP.

The goal of this work is to practice a penetration testing methodology on an IoT device inside an isolated virtual environment. I set up a lab made of two virtual machines: a target machine running IoTGoat and an attacking machine running Kali Linux. This architecture allows every manipulation to take place without exposing any external system.

This first part covers the lab setup, network reconnaissance, and the discovery of a backdoor service listening on an unusual port. [Part 2](/posts/lab-iotgoat-penetration-testing-part-2/) covers exploiting that backdoor, auditing the recovered password hashes, and using the cracked credentials over SSH.

All tests were carried out exclusively inside the isolated virtual lab set up for this purpose.

## Environment Setup

### Overview of the IoTGoat Platform

For this workshop, I used **IoTGoat**, a vulnerable platform developed by OWASP for learning penetration testing on connected devices. The project simulates a realistic IoT environment by reproducing network services, APIs, and firmware representative of what can be found on a real connected device. This machine runs on an OpenWrt-based system, with a `BusyBox v1.28.4` shell, which required particular attention regarding the compatibility of standard Linux commands throughout the lab.

![IoTGoat OpenWrt environment](/assets/img/posts/Labs/IoT/01-iotgoat-vm-overview.png)
_Figure 1: IoTGoat virtual machine interface running OpenWrt and BusyBox v1.28.4._

### Lab Architecture

I built an isolated lab using **VMware Workstation 25.0.1**, installed on a Linux host system. The architecture consists of two virtual machines:

| Machine | System | Role |
|---|---|---|
| VM1 | Kali Linux | Attacking machine |
| VM2 | IoTGoat | Vulnerable target machine |

I configured both machines on the same isolated virtual network, with no connection to the internet, in line with the security requirement for a contained environment during any offensive manipulation.

### Isolated Virtual Network Configuration

I assigned the following addressing scheme to the `192.168.56.0/24` network:

- Kali Linux: `192.168.56.30/24`, interface `eth0`
- IoTGoat: `192.168.56.20/24`, interface `eth0`

I configured both virtual machines' network adapters in `Host-only` mode, to guarantee an isolated network between the attacker and the target, with no connection to the internet. Both interfaces came up, and the routing tables on both machines showed a route to `192.168.56.0/24` via `eth0`.

### Connectivity Check

I validated connectivity between the two machines with a bidirectional ping test, which succeeded in both directions.

![Ping from Kali to IoTGoat](/assets/img/posts/Labs/IoT/02-ping-kali-to-iotgoat.png)
_Figure 2: Successful ping test from Kali to IoTGoat._

![Ping from IoTGoat to Kali](/assets/img/posts/Labs/IoT/03-ping-iotgoat-to-kali.png)
_Figure 3: Successful ping test from IoTGoat to Kali._

## Reconnaissance and Service Scanning

### Port Scanning

A full TCP SYN scan across all 65535 ports can be run with the following command, adapted to this lab's addressing:

```bash
sudo nmap -sS -p- 192.168.56.20 -T4 -oX file1.nmap
```

I found that this exhaustive scan requires a significant amount of time against this target: a reference run of this same scan reported a duration of 2621 seconds, roughly 43 minutes, to complete. Given this time constraint, I chose to target a restricted set of ports relevant to the lab instead of scanning the full range. I ran the following command:

```bash
sudo nmap -sS -p 22,53,80,443,5000,5515,65534 192.168.56.20 -T4 -oX file1.nmap
```

This choice is not a strictly exhaustive scan, but it stays consistent with the goal of this step, which is to identify the active services on the target ahead of the following steps.

![Nmap targeted scan](/assets/img/posts/Labs/IoT/04-nmap-targeted-scan.png)
_Figure 4: Nmap scan result on the targeted ports of the IoTGoat machine._

### Results Analysis

The scan revealed ssh, domain, http and https open as expected, port 5000 closed (open in a reference run of this same lab, likely a service that doesn't start automatically on every image build), and two ports with no recognizable service: 65534/tcp and, more interestingly, `5515/tcp`, flagged as `unknown`. That second one is not a standard port, and it is the one I chose to investigate further.

## Identifying a Suspicious Service

### Targeted Scan and Service Identification

I ran a targeted scan on port 5515 to confirm its state:

```bash
sudo nmap -p 5515 192.168.56.20
```

![Nmap port 5515 open](/assets/img/posts/Labs/IoT/05-nmap-port-5515-open.png)
_Figure 5: Confirmation that port 5515/tcp is open on IoTGoat._

This confirms the open state of the port but does not identify the service. I then ran a version detection scan with the `-sV` option:

```bash
sudo nmap -sV -p 5515 192.168.56.20
```

This scan took 139.59 seconds to run and did not let nmap match the service to a known signature in its database. The fingerprint it captured, however, contains plaintext returned by the service that makes its purpose obvious: a welcome banner explicitly referencing an IoTGoat backdoor, followed by a series of `sh: <probe text>: not found` lines for each probe nmap sent (GetRequest, HTTPOptions, RTSPRequest, Help, and so on). That pattern means the data received on this port isn't handled by a structured application protocol at all: it's passed straight to the machine's `sh` shell, which tries to execute it as a command and fails to recognize it.

![Nmap service fingerprint on port 5515](/assets/img/posts/Labs/IoT/06-nmap-port-5515-fingerprint.png)
_Figure 6: Nmap service fingerprint on port 5515, showing the backdoor banner and the shell-like behavior of the service._

### Interpreting the Results

The fingerprint analysis lets me conclude that port 5515/tcp hosts a service deliberately designed as a backdoor on IoTGoat, for educational purposes. The welcome banner leaves no doubt about the intent of this service, and the behavior where any data sent is interpreted as a shell command suggests the service pipes the TCP stream input directly to a command interpreter on the target machine, with no prior authentication. That would mean a simple TCP connection to this port, with no further exploitation step, could be enough to execute commands on IoTGoat. I distinguish here between a plain TCP connection accepted by the service and actual code execution, which I only confirm by interacting manually with the service, covered in [Part 2](/posts/lab-iotgoat-penetration-testing-part-2/).