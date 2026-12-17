---
title: "Building a Snort NIDS, Part 2: Custom Rules, a Web Dashboard, and Attack Scenarios"
date: 2026-12-12 19:00:00 +0100
lab: "Network Security"
categories: [Labs, Network Security]
tags: [snort, nids, ids, nmap, sql-injection, php, mysql]
permalink: /posts/lab-snort-nids-part-2/
description: "Writing and testing a custom Snort rule, loading community signature sets, building a PHP/MySQL dashboard to replace BASE, and detecting an nmap XMAS scan and an HTTP SQL injection attempt."
---

This is the second part of a write-up on building a Snort network intrusion detection sensor. [Part 1](/posts/lab-snort-nids-part-1/) covers installing Snort on Ubuntu Server and testing its sniffer, packet logger, and base IDS configuration. This part covers writing a custom rule, loading the predefined signature sets, building a web dashboard to replace the now-unmaintained BASE tool, and running a couple of attack scenarios against the sensor.

## Writing and Testing a Local Rule

To check the detection engine actually works end to end, I wrote a rule in `/etc/snort/rules/local.rules` to flag any inbound ICMP request to the sensor:

```
alert icmp any any -> 192.168.1.8 any (msg:"Tentative connexion ICMP"; sid:1000001; rev:1;)
```

Two deliberate choices here: `sid:1000001`, above 1,000,000, since lower numbers are reserved for Snort's official rules; and an explicit destination address rather than a network variable, to remove any ambiguity about scope while filtering on the `ens37` interface.

```bash
sudo snort -A console -i ens37 -c /etc/snort/snort.conf
```

From Kali, I sent a series of pings at the sensor. Every packet triggered the alert immediately in Snort's console.

![Real-time local ICMP rule trigger in Snort console](/assets/img/posts/Labs/netsec/06-snort-local-icmp-console.png)
_Figure 1: Local ICMP rule firing in real time in the Snort console during a ping from Kali Linux._

`-A console` only sends alerts to stdout, so I restarted Snort without it (`sudo snort -i ens37 -c /etc/snort/snort.conf`) to let the `output alert_fast: snort.alert.fast` directive in `snort.conf` do its job. After another ping test and a clean `Ctrl+C`, I checked the log:

```bash
grep "1000001" /var/log/snort/snort.alert.fast
```

![Alerts logged in snort.alert.fast](/assets/img/posts/Labs/netsec/07-snort-alert-fast-log.png)
_Figure 2: ICMP rule alerts persisted in snort.alert.fast._

## Loading the Predefined Rule Sets

Installing Snort from the Ubuntu repositories pulls in a companion package that drops the predefined signatures straight into `/etc/snort/rules/`. Instead of one single `community.rules` file, this distribution splits them into 25 topic-based files (`community-sql-injection.rules`, `community-web-php.rules`, `community-exploit.rules`, and so on), on top of the standard sets like `scan.rules`. I checked the rules directory to confirm no external download was needed.

![Predefined rule sets in /etc/snort/rules/](/assets/img/posts/Labs/netsec/08-snort-rules-inventory.png)
_Figure 3: Predefined rule sets already present in /etc/snort/rules/._


## Enabling rules in snort.conf

```bash
sudo grep -E "community-.*\.rules|scan\.rules" /etc/snort/snort.conf
```

`scan.rules` and six web-focused community rule files were already active by default. Running a full validation test confirmed everything loaded correctly, with several thousand active detection signatures in memory. The only warnings at load time flagged a few duplicate `include` directives in Ubuntu's default config, which Snort simply ignores.

```bash
sudo snort -T -c /etc/snort/snort.conf
```

![Validation of predefined rules loaded via snort -T](/assets/img/posts/Labs/netsec/09-snort-rules-validation.png)
_Figure 4: Rule loading and signature count after validation with snort -T._

## Building a Web Dashboard to Replace BASE

BASE hasn't been maintained in years and doesn't play well with a modern Ubuntu setup, recent PHP versions included, on top of the fact that recent Snort packages dropped the `output database` plugin entirely. So instead of fighting that, I built a dashboard around a simpler pipeline:

```
Snort (alert_fast) -> /var/log/snort/snort.alert.fast -> PHP CLI script (ingest_snort.php) -> MySQL (snort_db) -> Web interface (Apache2 / snort.php)
```

A few things this gets me over the original BASE architecture: the whole stack (Apache2, MySQL, PHP) runs on maintained, official packages with nothing obsolete in the chain. Detection and storage stay decoupled, Snort just writes sequentially to a flat text file without waiting on SQL transactions. The ingestion script hashes each alert line with SHA-256 before inserting it, so re-running the import never creates duplicates. And the web layer uses prepared PDO statements against SQL injection and escapes its HTML output against XSS, while staying light on the sensor's resources.

After installing `mysql-server`, `php`, and `php-mysql` alongside Apache2, I created a `snort_db` database, a dedicated user, and an `alerts` table to hold the fields extracted from the logs: timestamp, signature ID, message, priority, protocol, source and destination addresses.

Two components tie it together: `/usr/local/bin/ingest_snort.php`, which parses each line of `snort.alert.fast` with a regular expression and feeds the `alerts` table, and `/var/www/html/snort.php`, which queries `snort_db` to display key metrics and the full alert history.

![Custom Snort IDS web dashboard overview](/assets/img/posts/Labs/netsec/10-snort-dashboard-overview.png)
_Figure 5: Overview of the custom Snort alert dashboard on Apache2._

The dashboard supports filtering by protocol, priority, or a free-text search across IPs, SIDs, or message keywords. Filtering on SID `1000001`, the custom ICMP rule, immediately isolated the alerts generated by the ping tests from Kali.

![Dashboard filtering local ICMP alerts (SID 1000001)](/assets/img/posts/Labs/netsec/11-snort-dashboard-filter-icmp.png)
_Figure 6: Dashboard filtered on the local ICMP signature (SID 1000001)._

## Additional Test Scenarios

### Detecting an Nmap Scan

To check the reconnaissance rules loaded from `scan.rules`, I targeted the active signature for nmap XMAS scans (SID 1228), which flags TCP segments with the FIN, PSH, and URG flags all set at once.

With Snort listening on the sensor's interface, I ran an XMAS scan from Kali against ports 22 and 80:

```bash
sudo nmap -sX -p 22,80 192.168.1.8
```

![Nmap XMAS scan launched from Kali Linux](/assets/img/posts/Labs/netsec/12-nmap-xmas-scan-kali.png)
_Figure 7: XMAS scan launched from Kali against the Ubuntu Server sensor._

After stopping the capture and syncing the MySQL database, the four alerts generated showed up right away in the dashboard.

![SCAN nmap XMAS alerts (SID 1228) in web dashboard](/assets/img/posts/Labs/netsec/13-snort-dashboard-nmap-xmas.png)
_Figure 8: SCAN nmap XMAS alerts (SID 1228) in the dashboard._

### Detecting an HTTP Request

To test application-layer inspection on web traffic, I targeted SID 100000106, a SQL injection signature from `community-sql-injection.rules` that inspects established TCP sessions to the Apache2 server.

On this virtualized setup, TX checksum offloading on the `ens37` interface was initially causing Snort to drop outgoing SYN-ACK packets under its default checksum verification policy. I started Snort with `-k none` to let the stream5 preprocessor reassemble the HTTP session properly:

```bash
sudo snort -i ens37 -k none -c /etc/snort/snort.conf
```

From Kali, I sent an HTTP request carrying the matching payload with curl:

```bash
curl -i -s "http://192.168.1.8/rawdocdata.asp?cmd=exec" | head -n 1
```

![Simulated HTTP SQLi request sent via curl](/assets/img/posts/Labs/netsec/14-curl-sqli-request-kali.png)
_Figure 9: HTTP request with the SQLi payload sent from Kali via curl._

Apache2 predictably returned a 404, since the target script doesn't actually exist on the server, but Snort caught the request the moment it hit the network interface. After syncing with the database, the priority-1 alert showed up in the dashboard.

![HTTP SQLi detection (SID 100000106) in web dashboard](/assets/img/posts/Labs/netsec/15-snort-dashboard-http-sqli.png)
_Figure 10: Detection of the HTTP SQL injection attempt (SID 100000106) in the dashboard._

## Conclusion

Putting this sensor together, from raw packet capture on the wire to alerts surfaced in a dedicated web console, turned into a real exercise in systems and network design, not just a Snort install walkthrough.

Writing a custom rule and loading the community signature sets made the relationship between network preprocessors and application-layer detection very concrete. The gap in HTTP alerts I ran into partway through was the most instructive part: TCP checksum offloading on the virtualized network layer was breaking session tracking, and no amount of correct rule syntax would have caught the SQL injection attempt until the checksum verification policy got adjusted.

Building a custom ingestion pipeline instead of relying on BASE turned out to be a decent exercise in its own right. Keeping log extraction separate from storage and display kept the sensor itself lightweight while still giving the data real structure. Hashing each alert before insertion ruled out duplicates on repeated syncs, and prepared statements kept the querying side both fast and safe.

The scenarios I ran, from a basic ICMP rule through a stealth port scan to a simulated web attack, all came through the pipeline consistently. That said, this setup still has the limits any passive NIDS has: no inline blocking the way an IPS would do, and increasingly less visibility as more traffic moves to encrypted channels. In a production setup, a sensor like this is really just the first layer of network telemetry, meant to feed into a centralized SIEM and whatever automated response sits behind it.