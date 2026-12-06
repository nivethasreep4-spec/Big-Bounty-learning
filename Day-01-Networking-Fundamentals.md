# Day 01 – Networking Fundamentals 🔐

Learning Path: Bug Bounty Hunting  
Level:Beginner  
Day:01 / 56  
Status:Completed ✅

## 1. What I Learned

Today, I explored the fundamentals of computer networking.

Topics covered:
- IP Address (IPv4 and IPv6)
- Subnet Mask
- Default Gateway
- DNS (Domain Name System)
- Port Numbers
- HTTP vs HTTPS
- TCP vs UDP
- Client-Server Communication
- Network Packets
- ICMP Protocol

## 2. Practical Exercises – Windows CMD

### Exercise 1: ipconfig

Command:
```bash
ipconfig
```

Purpose:
To view network configuration, including IP addresses, subnet masks and default gateways.

### Exercise 2: nslookup

Command:
```bash
nslookup example.com
```

Purpose:
To understand DNS resolution and observe how a domain name maps to IP addresses.

Observation:
Successfully received IPv4 and IPv6 address records.

### Exercise 3: ping

Command:
```bash
ping example.com
```

Purpose:
To test network connectivity using ICMP Echo Request and Echo Reply messages.

Results:

| Parameter | Result |
|---|---|
| Packets Sent | 4 |
| Packets Received | 4 |
| Packets Lost | 0 |
| Packet Loss | 0% |
| Minimum Time | 34 ms |
| Maximum Time | 614 ms |
| Average Time | 186 ms |

## 3. Understanding Network Packets

A packet is a small unit of data transmitted across a network.

During the ping experiment:
- Windows sent 4 ICMP Echo Request packets.
- The destination returned 4 ICMP Echo Reply packets.
- All 4 packets received replies.
- Packet loss was 0%.

## 4. Key Takeaways

- Understood basic network addressing.
- Learned how DNS resolution works.
- Identified the purpose of a default gateway.
- Practised basic network commands.
- Understood ICMP and packet transmission.
- Learned how to interpret ping statistics.

## 5. Tools Used

- Windows Command Prompt
- ipconfig
- nslookup
- ping

## 6. Learning Progress

**Level:** Beginner

**Completed:** Day 01 – Networking Fundamentals

**Next:** Day 02 – Web Architecture and Client-Server Communication

---

Learning step by step towards understanding Web Security and Bug Bounty Hunting.

#BugBounty #CyberSecurity #Networking #LearningInPublic
