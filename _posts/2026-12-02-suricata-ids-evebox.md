---
title: "Suricata IDS: Custom Rules, False Positive Analysis, and Alert Triage with EveBox"
date: 2026-12-02 15:00:00 +0100
lab: "Network Security"
categories: [Labs, Network Security]
tags: [suricata, ids, evebox, docker, false-positives, nmap]
permalink: /posts/suricata-ids-evebox-alert-triage/
description: "Writing custom Suricata rules for ICMP, DNS, HTTP, HTTPS, and TCP SYN traffic, triggering each one from a Kali attacker, analyzing their false positive rate, and setting up EveBox in Docker for alert triage."
---

I set up a signature-based network intrusion detection system with **Suricata**, to get a concrete feel for how a simple rule turns into an alert, how to read what comes out the other end, and where that kind of detection falls apart in practice, mainly around false positives.

Suricata ran in passive IDS mode directly on my Linux host, which acted as the detection point, while a Kali Linux VM on the same network played the attacker, generating the traffic to analyze. I wrote five local rules targeting ICMP, DNS, HTTP, HTTPS, and TCP packets carrying the SYN flag, then triggered each one from Kali in turn. On top of that, I set up EveBox through Docker for a web interface to browse the alerts, a lot more readable than going through the raw log files by hand.

## Lab Architecture

Suricata is an open-source network intrusion detection and prevention engine (IDS/IPS), built by the Open Information Security Foundation. It analyzes traffic in real time, applies signature-based detection rules, and produces usable logs: a readable alert file (`fast.log`) and a richer JSON event stream (`eve.json`), better suited for tooling. Here, Suricata runs purely in IDS mode, passive detection with no active blocking.

I installed Suricata straight on my Linux host rather than a dedicated VM. The relevant interface is `vmnet1`, set to `192.168.1.1/24`, a VMware host-only network. Kali sits on the same network at `192.168.1.4/24`. I checked connectivity between the two with a ping before going further.

## Installing and Configuring Suricata

```bash
sudo apt update
sudo apt install -y suricata jq tcpdump
```

```bash
suricata -V
```

```text
This is Suricata version 7.0.3 RELEASE
```

![Suricata version check](/assets/img/posts/Labs/netsec/01-suricata-ids-version.png)
_Figure 1: Checking the installed Suricata version._

I wrote five simple rules into `/etc/suricata/rules/local.rules`, targeting ICMP traffic, DNS queries, HTTP requests, HTTPS requests, and TCP packets carrying the SYN flag:

```bash
sudo tee /etc/suricata/rules/local.rules >/dev/null <<'EOF'
alert icmp any any -> any any (msg:"TP: ICMP Echo detected"; sid:1000001; rev:1; priority:3;)
alert udp any any -> any 53 (msg:"TP: DNS query detected"; sid:1000002; rev:1; priority:2;)
alert tcp any any -> any 80 (msg:"TP: HTTP request detected"; sid:1000003; rev:1; priority:2;)
alert tcp any any -> any 443 (msg:"TP: HTTPS (port 443) detected"; sid:1000004; rev:1; priority:2;)
alert tcp any any -> any any (msg:"TP: TCP SYN packet detected"; flags:S; sid:1000005; rev:1; priority:3;)
EOF
```

Each rule relies on a simple criterion (ICMP type, destination port, or TCP flag), to keep the signature-to-alert logic easy to follow.

![Local rules file content](/assets/img/posts/Labs/netsec/02-suricata-ids-local-rules.png)
_Figure 2: Content of the local.rules file._

I then checked the rule-loading settings in `/etc/suricata/suricata.yaml`. `default-rule-path` pointed by default to `/var/lib/suricata/rules`, an empty directory on my install, while the default rule files shipped by the package lived in `/etc/suricata/rules`. I fixed that:

```yaml
default-rule-path: /etc/suricata/rules
```

I also trimmed `rule-files` down to just the local rule, dropping the default reference to `suricata.rules` (the Emerging Threats file normally pulled in by `suricata-update`, unused here), which was absent on my install and caused the config test to fail:

```yaml
rule-files:
  - local.rules
```

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
```

```text
Notice: suricata: This is Suricata version 7.0.3 RELEASE running in SYSTEM mode
Notice: suricata: Configuration provided was successfully loaded. Exiting.
```

![Configuration test success](/assets/img/posts/Labs/netsec/03-suricata-ids-config-test.png)
_Figure 3: Successful configuration test after fixing the rule path._

## Starting Suricata

```bash
ip a
```

The relevant interface is `vmnet1`, at `192.168.1.1/24`, the VMware host-only network connecting both machines.

![vmnet1 interface identification](/assets/img/posts/Labs/netsec/04-suricata-ids-vmnet1-ip.png)
_Figure 4: Identifying the vmnet1 network interface._

```bash
sudo pkill -f suricata || true
sudo suricata -c /etc/suricata/suricata.yaml -i vmnet1 -v
```

```text
Info: detect: 1 rule files processed. 5 rules successfully loaded, 0 rules failed, 0
Info: runmodes: vmnet1: creating 8 threads
Notice: threads: Threads created -> W: 8 FM: 1 FR: 1   Engine started.
```

All 5 rules loaded with no failures, and capture started on `vmnet1` with 8 processing threads, matching the number of cores available.

![Suricata foreground start](/assets/img/posts/Labs/netsec/05-suricata-ids-foreground-start.png)
_Figure 5: Starting Suricata in the foreground on vmnet1._

Before running the test sequence, I cleared the log files once to exclude any older background noise:

```bash
sudo truncate -s 0 /var/log/suricata/eve.json
sudo truncate -s 0 /var/log/suricata/fast.log
```

## Test Scenarios from Kali

### ICMP Ping

```bash
ping -c 4 192.168.1.1
```

![ICMP ping from Kali](/assets/img/posts/Labs/netsec/06-suricata-ids-kali-ping.png)
_Figure 6: Running the ICMP ping from Kali._

```bash
sudo tail -f /var/log/suricata/fast.log
```

![ICMP alert in fast.log](/assets/img/posts/Labs/netsec/07-suricata-ids-icmp-fast-log.png)
_Figure 7: ICMP Echo detected alert in fast.log._

**Analysis:** `sid:1000001` fires on the ICMP exchange between Kali and the host triggered by `ping`. The alert label (`TP: ICMP Echo detected`) is slightly misleading because the rule omits `itype:8`, so it actually catches any ICMP type, including `Port Unreachable` replies and IPv6 neighbor discovery frames. The false positive risk is high, since ICMP is routinely used for legitimate connectivity checks. A fix would restrict ICMP to admin hosts only, target Echo Request specifically (`itype:8`), and apply a threshold against network sweeps.

### DNS Query

```bash
dig @192.168.1.1 example.com
```

![DNS query from Kali](/assets/img/posts/Labs/netsec/08-suricata-ids-kali-dns.png)
_Figure 8: Running the DNS query from Kali._

![DNS alert in fast.log](/assets/img/posts/Labs/netsec/09-suricata-ids-dns-fast-log.png)
_Figure 9: DNS query detected alert in fast.log._

**Analysis:** `sid:1000002` fires on any UDP datagram to port 53, so every legitimate name resolution done by the system or a browser trips the same rule. The false positive risk here is very high. A fix would restrict outbound DNS at the firewall to approved internal resolvers, and replace this generic rule with an application-layer signature (`dns.query`) targeting suspicious domains or DNS tunneling attempts specifically.

### HTTP Request

On the host:

```bash
cd /tmp
sudo python3 -m http.server 80
```

From Kali:

```bash
curl -v [http://192.168.1.1/](http://192.168.1.1/)
```

![HTTP request from Kali](/assets/img/posts/Labs/netsec/10-suricata-ids-kali-http.png)
_Figure 10: Running the HTTP request from Kali._

![HTTP alert in fast.log](/assets/img/posts/Labs/netsec/11-suricata-ids-http-fast-log.png)
_Figure 11: HTTP request detected alert in fast.log._

**Analysis:** `sid:1000003` fires on any TCP segment to port 80, so it flags every legitimate HTTP session (alongside `sid:1000005` on the initial SYN of the handshake, since it only checks the port). A fix would move web services to HTTPS, close port 80 if unused, and replace this with targeted application-layer inspection (`http.uri`, `http.user_agent`) to catch actual malicious requests like scanner traffic or injection attempts.

### HTTPS Request

I first generated a temporary self-signed X.509 certificate with `openssl` and started a TLS listener on the host (`192.168.1.1:443`), then queried it from Kali:

```bash
curl -vk [https://192.168.1.1/](https://192.168.1.1/)
```

![HTTPS request from Kali](/assets/img/posts/Labs/netsec/12-suricata-ids-kali-https.png)
_Figure 12: Running the HTTPS request from Kali._

![HTTPS test result](/assets/img/posts/Labs/netsec/13-suricata-ids-https-result.png)
_Figure 13: Result of the HTTPS test._

**Analysis:** `sid:1000004` fires as soon as the TCP packets on port 443 arrive (alongside `sid:1000005` on the initial SYN). Same issue as HTTP: it only checks the destination port, so it flags all legitimate HTTPS traffic. A fix would close the test TLS listener once done, use certificates from a trusted CA in production instead of bypassing verification with `-k`, restrict port 443 at the firewall, and replace this with TLS-aware inspection (`tls.sni`, JA3 fingerprints).

### Nmap SYN Scan

```bash
nmap -sS -p1-200 -T4 192.168.1.1
```

![Nmap SYN scan from Kali](/assets/img/posts/Labs/netsec/14-suricata-ids-kali-nmap-syn.png)
_Figure 14: Running the SYN scan from Kali._

![SYN alerts in eve.json](/assets/img/posts/Labs/netsec/15-suricata-ids-syn-eve-json.png)
_Figure 15: SYN packet alerts in eve.json._

![SYN alerts in fast.log](/assets/img/posts/Labs/netsec/16-suricata-ids-syn-fast-log.png)
_Figure 16: SYN packet alerts in fast.log._

**Analysis:** `nmap -sS -p1-200` sends 200 consecutive SYN packets without completing the handshake, firing `sid:1000005` once per probed port. The same signature fires on every legitimate TCP connection too, since a normal client also starts with a SYN packet. A fix would add a per-source-IP rate threshold (`threshold` / `detection_filter`) so it only alerts on bursts hitting multiple ports, close unused services, and block scanning behavior at the firewall or an IPS.

## Setting Up EveBox

To browse these alerts without adding extra load to the host's own configuration, I ran EveBox as a Docker container. Docker was already installed, so I just checked the version and that the daemon was active:

```bash
docker --version
sudo systemctl enable --now docker
sudo systemctl status docker --no-pager
```

![Docker version and active status](/assets/img/posts/Labs/netsec/17-evebox-docker-status.png)
_Figure 17: Checking the Docker version and the active service status._

I started the `evebox` container from the official `jasonish/evebox:latest` image, mounting `/var/log/suricata` read-only (`:ro`) to keep Suricata's logs untouched, and persisting EveBox's SQLite store in a named volume. The `--input` flag ingests the events already logged from the earlier tests, and I restricted port 5636 to the local interface:

```bash
sudo docker run -d \
  --name evebox \
  -p 127.0.0.1:5636:5636 \
  -v /var/log/suricata:/var/log/suricata:ro \
  -v evebox-data:/var/lib/evebox \
  jasonish/evebox:latest \
  evebox server -D /var/lib/evebox --datastore sqlite --no-tls --input /var/log/suricata/eve.json
```

```bash
sudo docker ps -f name=evebox
```

![EveBox container status](/assets/img/posts/Labs/netsec/18-evebox-container-ps.png)
_Figure 18: Starting the EveBox container and checking its active status._

On first run against an empty SQLite store, EveBox auto-generates an admin account and prints its credentials to the container's logs:

```bash
sudo docker logs evebox
```

![EveBox credentials in Docker logs](/assets/img/posts/Labs/netsec/19-evebox-docker-logs.png)
_Figure 19: Retrieving the admin credentials and confirming eve.json ingestion in the Docker logs._

I opened a browser on the host at `http://127.0.0.1:5636` and logged in with those credentials.

![EveBox login page](/assets/img/posts/Labs/netsec/20-evebox-login-page.png)
_Figure 20: EveBox's web login page on port 5636._

### Browsing the Alerts

Once logged in, the Inbox view groups events from `eve.json` automatically by signature, source, and destination. It showed 9 consolidated alert groups covering every scenario run from Kali:

- **Port scan** (`TP: TCP SYN packet detected`): 203 occurrences grouped into a single line, reflecting the burst of SYN segments from the `nmap -sS` scan along with the initial SYNs from the earlier TCP tests.
- **Web traffic** (`TP: HTTP request detected` and `TP: HTTPS (port 443) detected`): 2 occurrences each, matching the `curl` requests on ports 80 and 443.
- **Name resolution** (`TP: DNS query detected`): 3 occurrences with decoded metadata (`app_proto:dns`, `rrname:example.com`), followed by 4 `TP: ICMP Echo detected` alerts from the host back to Kali, triggered by ICMP Port Unreachable responses.
- **Network diagnostics** (`TP: ICMP Echo detected`): the IPv4 alert from the `ping` command, plus several IPv6 link-local groups (`fe80::...` to `ff02::0002` and `ff02::0016`) tied to automatic neighbor and router discovery traffic.

The grouping EveBox does noticeably beats scrolling through raw `fast.log`: the occurrence counter keeps a port scan from flooding the view, and pulling the decoded JSON fields straight out means I can see which domain got queried without running `jq` on the side.

![EveBox Inbox alert grouping](/assets/img/posts/Labs/netsec/21-evebox-inbox-alerts.png)
_Figure 21: Grouped alert view in EveBox's Inbox._

## Takeaways

I ended up with a full working detection chain between my host and a Kali VM, five custom signatures catching ICMP, DNS, HTTP, HTTPS, and a SYN scan in real time.

Going through `fast.log` and `eve.json` made the limits of port- and flag-based signatures pretty obvious. Rules that broad generate a lot of false positives on ordinary traffic, whether it's IPv6 link-local discovery frames tripping the ICMP rule or routine TCP connections firing the `flags:S` signature. Getting past that means adding threshold filters and moving detection up to the application layer (`dns.query`, `http.uri`, `tls.sni`) to actually separate normal traffic from something worth looking at.

Running EveBox in Docker made the difference in triage obvious too: 203 scan packets collapsing into one grouped line, with JSON metadata extracted automatically, beats scrolling raw log files by a wide margin. The natural next step from here would be pushing this passive setup toward active defense, switching Suricata to IPS mode or wiring its alerts into an automated blocking mechanism to filter scanning sources dynamically.
