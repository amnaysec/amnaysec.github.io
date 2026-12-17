---
title: "Building a Snort NIDS, Part 1: Installation, Sniffing, and Detection Setup"
date: 2026-12-12 18:00:00 +0100
lab: "Network Security"
categories: [Labs, Network Security]
tags: [snort, nids, ubuntu, ids, packet-capture]
permalink: /posts/lab-snort-nids-part-1/
description: "Installing Snort on Ubuntu Server, testing its sniffer and packet logger modes, and validating its IDS configuration ahead of writing custom detection rules."
---

## Introduction

This lab covers setting up a network intrusion detection system with **Snort**, from raw packet capture up to signature-based detection and alert logging.

For the sensor, I went with Ubuntu Server, installing Snort straight from the official repositories instead of compiling it from source, which keeps things simpler to maintain without losing any functionality.

For test traffic, I used a Kali Linux machine on the same host-only network as the Snort sensor. For alert visualization, since the classic BASE tool is no longer maintained and breaks on recent PHP, I built a small web dashboard in PHP on Apache2 instead, which I cover in [Part 2](/posts/lab-snort-nids-part-2/).

This first part covers installing Snort, testing its sniffer and packet logger modes, and setting up the base IDS configuration.

## Lab Architecture

Snort is an open-source network intrusion detection engine, able to analyze traffic in real time and log packets on an IP network based on signature rules. It can run in four distinct modes: packet sniffer, traffic logger, IDS when applying rules to generate alerts, and IPS when configured to actively block matching traffic.

I set up a virtual lab under VMware Workstation, with both machines on the same host-only network `vmnet1`:

| Machine | Role | IP address |
|---|---|---|
| Ubuntu Server | Snort sensor (IDS) | 192.168.1.8 |
| Kali Linux | Attacking / client machine | 192.168.1.4 |

Since traffic from Kali targets the sensor's interface directly (ping, HTTP requests, nmap scans), Snort captures it natively with no special switch configuration needed.

For alert visualization, I replaced BASE with a PHP/Apache2 web interface, covered in Part 2.

## Installing Snort

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y snort
```

During installation, the interactive wizard asked for the network interface to monitor, then the local network range in CIDR format (`192.168.1.0/24`), before asking for the interface a second time to finalize the setup.

![Snort network interface selection during installation](/assets/img/posts/Labs/netsec/01-snort-install-interface.png)
_Figure 1: Interface selection during Snort's installation._

I checked that Snort installed correctly and was functional.

![Snort version verification](/assets/img/posts/Labs/netsec/02-snort-version-check.png)
_Figure 2: Snort version check._

## Sniffer Mode

I started Snort as a plain sniffer, with detailed link, network, and transport layer headers, on the interface connected to my lab network:

```bash
sudo snort -vde -i ens37
```

While Snort ran in the foreground, I sent a ping from Kali to the sensor and watched the matching ICMP packets get captured, confirming sniffer mode works fine with no configuration file needed at this stage.

![Snort sniffer mode capturing ICMP ping](/assets/img/posts/Labs/netsec/03-snort-sniffer-icmp.png)
_Figure 3: ICMP ping from Kali captured in sniffer mode._

## Packet Logger Mode

```bash
sudo mkdir -p /var/log/snort
sudo snort -dev -l /var/log/snort
```

During this capture, I sent another ping from Kali. The packets landed in a binary pcap file, automatically named. To replay it, I used Snort's `-r` option, which reads an existing pcap capture instead of pulling live traffic off an interface:

```bash
sudo snort -dvr /var/log/snort/snort.log.1797096437
```

![Replaying Snort pcap log file](/assets/img/posts/Labs/netsec/04-snort-pcap-replay.png)
_Figure 4: Replaying the captured pcap log file with Snort._

## Setting Up IDS Mode

My first instinct was to configure MySQL for direct alert logging through Snort's `output database` plugin. Before going down that road, I checked what output plugins were actually compiled into the Ubuntu package's Snort binary:

```bash
strings $(which snort) | grep -i "^alert_\|^log_"
```

Only `alert_fast`, `alert_full`, `alert_syslog`, and `alert_unified2`/`log_unified2` showed up, with no `output database` and no `alert_csv`. So I built the rest of the setup around `alert_fast`, which writes one readable line of text per alert, instead of logging straight to MySQL.

I checked the existing configuration in `/etc/snort/snort.conf` before touching anything:

```bash
sudo grep -n "RULE_PATH" /etc/snort/snort.conf
sudo grep -n "^output" /etc/snort/snort.conf
```

`RULE_PATH` was already set to `/etc/snort/rules` by default on this Ubuntu install, and `output alert_fast: snort.alert.fast` was already active alongside the `unified2` outputs. Nothing needed changing on either front, the default Ubuntu configuration already matched what I needed.

```bash
sudo snort -T -c /etc/snort/snort.conf -i ens37
```

![Snort configuration validation output](/assets/img/posts/Labs/netsec/05-snort-config-test.png)
_Figure 5: Successful validation of the Snort configuration._

[Part 2](/posts/lab-snort-nids-part-2/) covers writing a custom ICMP rule, loading the predefined community rule sets, building the web dashboard, and running a few attack scenarios against the sensor.