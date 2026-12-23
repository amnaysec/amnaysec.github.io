---
title: "From IDS to IPS: Suricata Inline Blocking with a Wazuh SIEM/HIDS Backend"
date: 2026-12-06 21:00:00 +0100
mermaid: true
lab: "Network Security"
categories: [Labs, Network Security]
tags: [suricata, ips, wazuh, siem, hids, nfqueue, iptables, docker]
permalink: /posts/suricata-ips-wazuh-siem-hids/
description: "Moving Suricata from passive IDS mode to inline IPS blocking via NFQUEUE and iptables routing, sending its logs to Wazuh alongside a host agent, and testing both layers with HTTP path traversal and SSH brute force."
---

I already had Suricata running in passive IDS mode, logging alerts without touching traffic. The next step was to put it inline so it drops matching packets, and add Wazuh behind it to cover both network alerts and host-level events.

To block traffic, Suricata has to sit directly on the path packets take. That doesn't happen when two VMs share the same layer-2 virtual switch. I split the attacker and target onto two separate host-only networks and used my host machine as the routed gateway between them, running both Suricata and Wazuh on it.

```mermaid
flowchart LR
    A["Kali Linux<br/>192.168.1.4"] -->|vmnet1| B["Host<br/>Gateway / IPS / Wazuh<br/>192.168.1.1 / 192.168.2.1"]
    B -->|vmnet2| C["Ubuntu Server<br/>192.168.2.5"]
```

Every packet between Kali and the Ubuntu Server VM now crosses my host, which gives Suricata a chance to inspect or drop it before it reaches its destination.

On top of that, I deployed **Wazuh** (SIEM and HIDS) to collect Suricata's network logs alongside system logs from an agent on the target VM. Network IPS rules cannot read encrypted payloads like SSH, so catching an attack such as an SSH brute force still depends on what happens on the endpoint itself.

| Machine | Role | Network | Address |
|---|---|---|---|
| Kali Linux | Attacker | vmnet1 (192.168.1.0/24) | 192.168.1.4 |
| Host | Gateway / IPS / SIEM | vmnet1 and vmnet2 | 192.168.1.1 and 192.168.2.1 |
| Ubuntu Server | Monitored target | vmnet2 (192.168.2.0/24) | 192.168.2.5 |

I added a static route on Kali (`192.168.2.0/24 via 192.168.1.1`) so it sends target-bound traffic through the host, and set `192.168.2.1` as the default gateway on Ubuntu Server for the return path.

## Building the Segmented Network and Target VM

I created a second host-only virtual network, `vmnet2`, in VMware's Virtual Network Editor with the subnet `192.168.2.0/24`. Kali stays on `vmnet1`, and the target VM goes on `vmnet2`.

![VMware vmnet2 Host-Only network setup](/assets/img/posts/Labs/netsec/06-vmware-vmnet2-setup.png)
_Figure 1: Creating the vmnet2 Host-Only network (192.168.2.0/24) in VMware._

With both virtual interfaces up (`192.168.1.1` on `vmnet1` and `192.168.2.1` on `vmnet2`), the host sits between both subnets. By default, Linux drops packets that aren't addressed to it instead of forwarding them between interfaces, so I turned on IPv4 forwarding:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
sysctl net.ipv4.ip_forward
```

```text
net.ipv4.ip_forward = 1
```

![IPv4 forwarding enabled on host](/assets/img/posts/Labs/netsec/07-host-ipv4-forwarding.png)
_Figure 2: Enabling IPv4 forwarding on the host._

Then I created a headless Ubuntu Server VM on `vmnet2` with the static IP `192.168.2.5/24` and gateway `192.168.2.1`. SSH comes preinstalled on Ubuntu Server, and I added Apache2 for the HTTP test later:

```bash
sudo apt update
sudo apt install -y apache2
sudo systemctl status ssh
sudo systemctl status apache2
```

Both services came up active. Apache doesn't need to be vulnerable to path traversal for the IPS test. It only needs to complete the TCP handshake on port 80; Suricata drops the malicious HTTP request on the gateway before Apache ever sees it.

## Deploying Wazuh and Enrolling the Agent

Before starting Wazuh, I raised `vm.max_map_count` on the host because `wazuh.indexer` runs on OpenSearch and expects a higher virtual memory map limit:

```bash
sudo sysctl -w vm.max_map_count=262144
```

I also capped the indexer's JVM heap (`-Xms1g -Xmx1g`) since the same host is running Suricata and the lab VMs.

I deployed the single-node stack from the official `wazuh-docker` repository via Docker Compose, then checked the container status:

```bash
sudo docker compose ps
```

| Service | Image | Status | Exposed ports |
|---|---|---|---|
| wazuh.dashboard | wazuh/wazuh-dashboard:4.14.11 | Up | 443 (web interface) |
| wazuh.indexer | wazuh/wazuh-indexer:4.14.11 | Up | 9200 |
| wazuh.manager | wazuh/wazuh-manager:4.14.11 | Up | 1514-1515, 514/udp, 55000 |

Ports `1514/tcp` and `1515/tcp` handle agent events and enrollment, `514/udp` takes syslog input, and `55000/tcp` serves the manager API.

![Wazuh Docker containers status](/assets/img/posts/Labs/netsec/01-wazuh-docker-ps.png)
_Figure 3: Checking the state of the three Wazuh containers via docker compose ps._

I opened `https://127.0.0.1` in a browser on the host, clicked through the self-signed certificate warning, and logged in with the default credentials.

![Wazuh Dashboard login page](/assets/img/posts/Labs/netsec/02-wazuh-dashboard-login.png)
_Figure 4: Wazuh Dashboard login page._

With Ubuntu Server already up on `vmnet2`, I enrolled it using the Dashboard's built-in agent wizard. It gives you a ready-to-run command with the manager address and enrollment key already filled in, so you don't have to edit the agent config by hand afterward. I checked the service status on the VM:

```bash
sudo systemctl status wazuh-agent
```

It showed `running`, and the agent appeared under **Agents** in the Dashboard:

| Field | Value |
|---|---|
| ID | 001 |
| Name | ubagent |
| IP address | 192.168.2.5 |
| Status | Active |
| OS | Ubuntu 22.04.5 LTS |
| Manager | node01 |
| Version | v4.14.11 |

![Wazuh agent ubagent active in Dashboard](/assets/img/posts/Labs/netsec/11-wazuh-agent-active.png)
_Figure 5: Wazuh agent ubagent active and enrolled in the Dashboard._

## Feeding Suricata Logs into Wazuh

To get Suricata alerts into Wazuh, I mounted the host's `/var/log/suricata` directory into the `wazuh.manager` container in `docker-compose.yml`:

```yaml
- /var/log/suricata:/var/log/suricata:ro
```

Read-only (`:ro`) is enough because Wazuh only reads these files. I recreated the container and verified the mount from inside:

```bash
sudo docker compose up -d
sudo docker exec single-node-wazuh.manager-1 ls -la /var/log/suricata
```

`eve.json` and the other Suricata logs showed up inside the container as expected.

![Suricata log volume mounted in wazuh.manager](/assets/img/posts/Labs/netsec/03-wazuh-suricata-volume-mount.png)
_Figure 6: Verifying the Suricata log volume mount inside the wazuh.manager container._

Next, I opened `/var/ossec/etc/ossec.conf` inside `wazuh.manager` and added a `<localfile>` block right before `</ossec_config>`:

```bash
sudo docker exec -it single-node-wazuh.manager-1 bash
vi /var/ossec/etc/ossec.conf
```

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
```

Using `json` tells Wazuh to parse each `eve.json` line as structured fields instead of plain text. I restarted the manager services to load the change:

```bash
sudo docker exec single-node-wazuh.manager-1 /var/ossec/bin/wazuh-control restart
```

![localfile block added to ossec.conf](/assets/img/posts/Labs/netsec/04-wazuh-ossec-conf-localfile.png)
_Figure 7: localfile block added to ossec.conf for reading eve.json._

To check that the pipeline worked before turning on IPS mode, I started Suricata passively on `vmnet2` with my local rules and pinged `192.168.2.1` from Ubuntu Server (`192.168.2.5`). Filtering **Discover** in the Wazuh Dashboard on `location: /var/log/suricata/eve.json` brought up the ICMP alert right away, so log collection, parsing, and indexing all lined up.

![Suricata events visible in Wazuh Discover](/assets/img/posts/Labs/netsec/05-wazuh-discover-eve-json.png)
_Figure 8: Suricata events visible in the Wazuh Dashboard, Discover section, filtered on eve.json._

## Switching Suricata to Inline IPS Mode

With routing, the target VM, and Wazuh log ingestion all working, I switched Suricata to inline mode using `NFQUEUE`. First, I added two `iptables` rules in the `FORWARD` chain to send traffic crossing between `vmnet1` and `vmnet2` to queue `0`:

```bash
sudo iptables -I FORWARD -i vmnet1 -o vmnet2 -j NFQUEUE --queue-num 0
sudo iptables -I FORWARD -i vmnet2 -o vmnet1 -j NFQUEUE --queue-num 0
```

These rules only hit packets routed between the two lab subnets. Traffic addressed directly to the host (like `ubagent` reporting to the Wazuh manager on `192.168.2.1`) goes through `INPUT`/`OUTPUT` instead of `FORWARD`, so it isn't affected. Between Kali and Ubuntu Server, though, packets now wait in queue `0` until a process reads them and returns a verdict. Forwarding effectively pauses until Suricata attaches to that queue.

![iptables FORWARD rules redirecting to NFQUEUE](/assets/img/posts/Labs/netsec/08-iptables-forward-nfqueue.png)
_Figure 9: iptables rules redirecting inter-network traffic to NFQUEUE._

Next, I appended a `drop` rule to `/etc/suricata/rules/local.rules` to catch HTTP path traversal attempts targeting `/etc/passwd`. Unlike `alert`, `drop` discards matching packets when Suricata runs inline. My first version used the `http.uri` buffer:

```bash
sudo tee -a /etc/suricata/rules/local.rules >/dev/null <<'EOF'
drop http any any -> any any (msg:"IPS: Path Traversal attempt to /etc/passwd blocked"; flow:to_server; http.uri; content:"../"; content:"etc/passwd"; distance:0; sid:2000001; rev:1; priority:1;)
EOF
```

![Suricata IPS drop rule added to local.rules](/assets/img/posts/Labs/netsec/09-suricata-ips-drop-rule.png)
_Figure 10: Initial version of the IPS drop rule in local.rules (using http.uri)._

Before running the actual HTTP test, I switched `http.uri` to `http.uri.raw`. In Suricata, `libhtp` normalizes `http.uri` before matching, which means dot-segments like `../` can be resolved away (turning `/../../etc/passwd` into `/etc/passwd`) and miss a literal `content:"../";` check. Checking the raw buffer avoids that normalization. I didn't grab a second screenshot after editing the file, so Figure 10 still shows the initial `http.uri` draft, while the rule that actually ran during the test was:

```text
drop http any any -> any any (msg:"IPS: Path Traversal attempt to /etc/passwd blocked"; flow:to_server; http.uri.raw; content:"../"; content:"etc/passwd"; distance:0; sid:2000001; rev:1; priority:1;)
```

I then started Suricata in inline mode attached to NFQUEUE `0`:

```bash
sudo suricata -c /etc/suricata/suricata.yaml -q 0
```


The **RX** and **TX** threads show up only in inline mode: they pull packets from `NFQUEUE` and pass Suricata's verdict back to the kernel. As soon as the engine started, traffic between `vmnet1` and `vmnet2` resumed under inspection.

![Suricata started in inline IPS mode on NFQUEUE 0](/assets/img/posts/Labs/netsec/10-suricata-nfqueue-start.png)
_Figure 11: Suricata started in inline IPS mode on NFQUEUE 0._

## Validation Scenarios

### Scenario 1: Inline IPS on Plaintext Traffic (HTTP Path Traversal)

First, I made sure normal routed traffic still passed through by pinging Ubuntu Server from Kali:

```bash
ping -c 4 192.168.2.5
```

![Ping between Kali and Ubuntu Server through host routing](/assets/img/posts/Labs/netsec/12-kali-ping-ubuntu-routing.png)
_Figure 12: Successful ping between Kali and the Ubuntu Server VM through host routing._

Then I sent an HTTP path traversal request to `/etc/passwd`. I passed `--path-as-is` so `curl` wouldn't collapse `/../../` on the client side before sending the packet:

```bash
curl --path-as-is -v "[http://192.168.2.5/../../etc/passwd](http://192.168.2.5/../../etc/passwd)"
```

![curl path traversal request timeout](/assets/img/posts/Labs/netsec/13-curl-path-traversal-timeout.png)
_Figure 13: curl request timing out after Suricata drops the packet before it reaches Apache._

I checked `eve.json` on the host to verify the alert and confirm the action was logged as blocked:

```bash
sudo jq -r 'select(.event_type=="alert") | "\(.timestamp) \(.alert.signature) \(.alert.action) \(.src_ip)->\(.dest_ip)"' /var/log/suricata/eve.json | tail -5
```

![eve.json alert confirming blocked action](/assets/img/posts/Labs/netsec/14-suricata-eve-json-blocked.png)
_Figure 14: eve.json alert confirming the blocked action on the path traversal attempt._

I then confirmed the same IPS alert landed in the Wazuh Dashboard under **Discover**:

![IPS alert visible in Wazuh Dashboard](/assets/img/posts/Labs/netsec/15-wazuh-ips-alert-dashboard.png)
_Figure 15: IPS alert showing up in the Wazuh Dashboard._

Packets from Kali cross the host's `FORWARD` chain into `NFQUEUE`, where Suricata matches the raw `../` sequence via `http.uri.raw` before `libhtp` normalizes it and drops the packet (`NF_DROP`) ahead of Apache. That works well for plaintext traffic traversing the gateway, though the limits are obvious: anything bypassing the gateway isn't inspected, a literal `../` check won't catch URL-encoded variants like `%2e%2e%2f` on its own, and HTTPS/TLS stays opaque without decryption in front of the sensor.

### Scenario 2: Host HIDS on Encrypted Traffic (SSH Brute Force)

To test the encrypted case, I ran an SSH brute-force attack from Kali against Ubuntu Server using `hydra`:

```bash
hydra -l root -P /usr/share/wordlists/rockyou.txt -t 4 -f ssh://192.168.2.5
```

![Hydra SSH brute-force attack from Kali](/assets/img/posts/Labs/netsec/16-kali-hydra-ssh-bruteforce.png)
_Figure 16: Launching the SSH brute-force attack with hydra from Kali._

Suricata didn't alert or drop anything here. Because SSH encrypts the session end to end, every login attempt just looks like regular TCP traffic on port 22 from the gateway's point of view.

On the Wazuh Dashboard, the local agent picked it up immediately and triggered two built-in SSH rules: `sshd: authentication failed` (SID `5760`) and `sshd: brute force trying to get access to the system` (SID `5763`, level 10).

![SSH brute-force alerts in Wazuh Dashboard](/assets/img/posts/Labs/netsec/17-wazuh-ssh-bruteforce-alerts.png)
_Figure 17: SSH brute-force alerts showing up in the Wazuh Dashboard via the HIDS agent._

Suricata wasn't misconfigured; payload-based network inspection just stops where encryption starts. The Wazuh agent covers that gap because it runs on `192.168.2.5` itself, reading `/var/log/auth.log` after `sshd` has already decrypted the authentication attempts. Seeing the alerts is only detection, though. Blocking this kind of attack in practice calls for automated IP bans via `fail2ban` or Wazuh Active Response, PAM account lockouts, and disabling password authentication in favor of SSH keys.

## Takeaways

Switching Suricata from IDS to inline IPS forced a real change in the lab topology: putting attacker and target on separate subnets and routing everything through the host via `iptables` and `NFQUEUE`. Feeding `eve.json` into Wazuh alongside `ubagent` pulled both network verdicts and host auth logs into the same dashboard.

The two test cases drew a clean line between the layers. Suricata stopped the plaintext HTTP path traversal before it touched Apache, while encrypted SSH sailed right past the gateway and got caught only inside `/var/log/auth.log` by the Wazuh agent. Setting both up side by side gave me a much clearer view of how Linux forwarding, `NFQUEUE`, URI normalization in `libhtp`, and host-level log monitoring actually fit together.
