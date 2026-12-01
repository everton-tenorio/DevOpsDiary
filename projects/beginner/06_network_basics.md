---
title: Network Diagnostics
description: Create a comprehensive network diagnostic toolkit to understand connectivity concepts
tags: [build, network, bash, diagnostics, troubleshooting]
---

## Learning Objectives

- Understand core networking concepts: IP addressing, DNS, routing
- Learn to troubleshoot network connectivity issues
- Develop skills in network performance analysis
- Interpret diagnostic tool outputs
- Create reusable network troubleshooting scripts

## Prerequisites

- Tasks 02 and 03
- Permission to test the targets you choose

## Requirements

You are required to write a script `network-diagnostics.sh` that accepts a hostname or IP address and performs comprehensive network diagnostics:

1. **Connection Testing**
   - Validate input format (hostname or IP)
   - Perform ICMP ping test with configurable count and packet size
   - Report packet loss percentage and RTT statistics (min/avg/max)
   - Test connection to common ports (80, 443, 22)

2. **Routing Analysis**
   - Run traceroute to the target
   - Count number of hops to destination
   - Calculate latency per hop
   - Detect routing anomalies (timeouts, high latency hops)

3. **DNS Investigation**
   - Forward and reverse DNS lookups
   - Query record types: A, AAAA, MX, TXT, CNAME
   - Check DNS resolution speed
   - Display TTL values

4. **Network Information**
   - Display local network configuration
   - Show active interfaces and their status
   - Display routing table
   - List established connections related to target

5. **Reporting**
   - Formatted, timestamped report
   - Summary section with pass/fail indicators
   - Save results to a structured log file
   - Recommend potential solutions for identified issues

## Automate and Verify

- **What can be automated?** Running the diagnostics on a schedule and keeping the logs, so you can see when a problem started.
- **How do you verify the result?** Test your script against known cases: a reachable host, a closed port, and a domain that does not exist. Confirm it reports each one correctly, and compare its answers with `dig` and `ping` run by hand.
- **What must stay under human control?** Where you point it. Only test hosts and networks you own or are authorized to test. Port probing of other people's systems can be illegal.

## Stretch Goals

- Add TLS/SSL certificate verification for HTTPS endpoints
- Implement parallel testing for faster results
- Add MTU discovery and path MTU testing
- Create ASCII visualizations of test results

## Deliverables

- `network-diagnostics.sh` script
- Sample outputs for different test scenarios
- Documentation covering usage, result interpretation, and troubleshooting recommendations
- A short written answer to the Automate and Verify questions

## References

- [Linux Networking Commands](https://www.tecmint.com/linux-networking-commands/)
- [DNS Concepts - Cloudflare](https://www.cloudflare.com/learning/dns/what-is-dns/)
- [Understanding traceroute](https://www.slashroot.in/how-does-traceroute-work-and-examples-using-traceroute-command)
- [Network Troubleshooting - Red Hat](https://www.redhat.com/sysadmin/troubleshooting-network-connectivity)
- [Netcat Guide - DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-use-netcat-to-establish-and-test-tcp-and-udp-connections)

---

Once you complete this task you will know how to use command-line tools to diagnose network issues and interpret their outputs - crucial skills for operating distributed systems where network problems are the most common failure point.
