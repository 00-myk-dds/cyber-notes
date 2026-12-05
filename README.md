# Week 1 · Day 2 — IPv4 addressing and subnetting
**Date:** 2026-12-01
**Resources:** Professor Messer N10-009, section 1.7 (videos 1–6) · subnettingpractice.com

## Daily log
- **Learned:** 
- **Confused:** 
- **Term:** 

## Key facts
- An IPv4 address is **32 bits**, split into **4 octets of 8 bits** each.
- A **subnet mask** splits an address into a **network part** (same for every device on the LAN) and a **host part** (unique per device).

| Special range | What it is |
|---|---|
| 10.0.0.0/8 | Private (Class A) |
| 172.16.0.0/12 (172.16.0.0 – 172.31.255.255) | Private (Class B) |
| 192.168.0.0/16 | Private (Class C) |
| 169.254.0.0/16 | APIPA: a device gave itself this because DHCP failed |
| 127.0.0.1 | Loopback: the device talking to itself |

## Common masks
| CIDR | Mask | Usable hosts |
|---|---|---|
| /24 | 255.255.255.0 | 254 |
| /25 | 255.255.255.128 | 126 |
| /26 | 255.255.255.192 | 62 |
| /27 | 255.255.255.224 | 30 |
| /28 | 255.255.255.240 | 14 |
| /29 | 255.255.255.248 | 6 |
| /30 | 255.255.255.252 | 2 |

**Usable hosts = 2^(host bits) − 2.** The 2

# Week 1 · Day 4 — TCP, UDP and the handshake
**Date:** 2026-12-03

## Daily log
- TCP handshake
- Term: TCP and UDP

## What I found in Wireshark
- DNS query: protocol DNS, destination port 53, source port was ephemeral
- Browser used QUIC (over UDP 443), so no TCP handshake. Used curl to force TCP
- Handshake frames: SYN → SYN-ACK → ACK
- TLS started with Client Hello (shows the site name: SNI)
- Connection closed with FIN packets
- MAC addresses only cover one hop; IP addresses are end-to-end

# Week 1 · Day 5 — DNS and HTTP
**Date:** 2026-12-05 (Friday's plan, caught up on Saturday)
**Resources:** TryHackMe Pre Security, Section 6 How The Web Works: DNS in Detail · HTTP in Detail · nslookup

## Daily log
- **Learned:** Cookies
- **Confused:** On how DNS is working
- **Term:** DNS and HTTP

## DNS
DNS turns names (example.com) into IP addresses, like a phone book.

**Who answers a DNS question (in order):**
1. Your PC's saved answers (cache)
2. **Recursive resolver**: usually your internet provider's DNS server. Mine is RCN (ns2.dns.rcn.net)
3. **Root server**: points to the right TLD server
4. **TLD server** (.com, .org…): points to the domain's authoritative server
5. **Authoritative server**: owns the real records and gives the final answer

- **Non-authoritative answer** = the answer came from a resolver that passed it on, not from the owner
- **TTL** = how long an answer may be saved before asking again

**Record types**
| Record | What it gives |
|---|---|
| A | IPv4 address |
| AAAA | IPv6 address |
| CNAME | Another name (an alias) |
| MX | Mail servers for the domain + preference number |
| TXT | Free text, often used to prove domain ownership and for email security |
| NS | The authoritative name servers for the domain |

## nslookup results
`nslookup -type=A|MX|NS <domain>`

| Domain | A (IP addresses) | MX (mail servers) | NS (name servers) |
|---|---|---|---|
| example.com | 2 IPs (Cloudflare) | Null MX: no email accepted | Cloudflare |
| google.com | 6 IPs | smtp.google.com | Google's own (ns1.google.com…) |
| bdebooks.com | 3 IPs | route1.mx.cloudflare.net | desi.ns.cloudflare.com |

## My answers
1. **More than one A record:** to share the load across different servers, and as a backup if one fails.
2. **MX preference:** lower number = first choice (highest priority). Higher numbers are backups.
3. **Who runs DNS:** Google runs its own DNS. example.com's DNS is run by Cloudflare.
4. **example.com's MX:** it's a **Null MX**, meaning the domain doesn't accept email. MX records are public on purpose, not encrypted.

## HTTP
- **Request** (client → server): method + path + headers (+ body)
- **Response** (server → client): status code + headers + body (the page)

**Methods**
| Method | Use |
|---|---|
| GET | Get a page or data |
| POST | Send data / create something (forms, logins) |
| PUT | Update something |
| DELETE | Delete something |

**Useful headers**
- `Host`: which website you want (one server can host many sites)
- `User-Agent`: your browser/software
- `Cookie` / `Set-Cookie`: how a site remembers you between requests (logins)
- `Content-Type`: what kind of data is in the body

## HTTP status codes
**1xx** info · **2xx** success · **3xx** redirect · **4xx** client error (your fault) · **5xx** server error (their fault)

| Code | Name | Meaning |
|---|---|---|
| 200 | OK | The request worked |
| 201 | Created | Something new was created (a new user, a new post) |
| 301 | Moved Permanently | The page has moved for good; go to the new address |
| 302 | Found | Temporary redirect; the page may move back later |
| 400 | Bad Request | Something in the request was wrong or missing |
| 401 | Unauthorized | You need to log in first |
| 403 | Forbidden | You're not allowed, even if logged in |
| 404 | Not Found | The page doesn't exist |
| 405 | Method Not Allowed | Wrong method, e.g. GET when the page expects POST |
| 500 | Internal Server Error | The server hit an error it couldn't handle |
| 503 | Service Unavailable | Server overloaded or down for maintenance |

**401 vs 403:** 401 = "who are you? log in." 403 = "I know who you are, and the answer is no."

## Security view
- **Lots of 401s** from one IP in a short time → possible **brute-force** login attack
- **Lots of 404s** from one IP → someone **scanning** for hidden pages
- **Sudden 500s** after strange requests → possibly someone testing for attacks like SQL injection (Week 8)
- **Null MX** helps stop spam and fake bounce emails using the domain
