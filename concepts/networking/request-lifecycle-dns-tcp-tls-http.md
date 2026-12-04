---
tags:
  - concept
  - networking
  - tls
  - http
  - status/learning
created: 2026-12-04
difficulty: 2
time-to-learn: 3h
---

<!-- time-to-learn = the (Xh) shown for this concept in every MOC (keep them equal) -->

# Networking - Request Lifecycle (DNS → TCP → TLS → HTTP)

**Prerequisites**: [[networking-fundamentals]], [[dns-resolution-and-domain-ownership]]
**Related to**: [[k8s-ingress]], [[cloudflare-dns-proxied-records-and-placeholders]]

---

## 🎯 TL;DR (30 seconds)

Opening `https://suiton.app/cart` = 4 steps in order: **DNS** (find the IP), **TCP** (open a connection), **TLS** (agree on a secret key), **HTTP** (ask for the page). Encryption starts **in the middle of TLS**, once the key is agreed. Before that, the domain name is visible; after, the page, cookies and content are not.

**Analogy**: DNS = **find the address**, TCP = **knock on the door**, TLS = **close the door and agree on a secret language**, HTTP = **place the order**. You still say the shop's name out loud on the doorstep (SNI), everything after is whispered.

---

## 🤔 When to Use?

### ✅ Good for
1. **Debugging "the site doesn't load"**: find which step fails (no IP? port closed? certificate error? HTTP 5xx?).
2. **Knowing what's private**: what the ISP / café Wi-Fi can and can't see.

### ❌ Bad for
- **Who owns the domain / where the DNS lives** → [[dns-resolution-and-domain-ownership]]

---

## 📚 Key Concepts

### 1. The four steps

**My understanding**:

```text
① DNS   "IP of suiton.app?"            UDP 53    clear (unless DoH / DoT)
② TCP   SYN → SYN-ACK → ACK            port 443  clear (IP + port, needed to route)
③ TLS   ClientHello + SNI "suiton.app" port 443  clear
        ServerHello + key exchange     ──────── ★ encryption starts here
        server certificate                       encrypted (TLS 1.3)
④ HTTP  GET /cart, Host, cookies, body           encrypted
```

**Why important**:
Each step fails differently: no IP = DNS, timeout = TCP (firewall, port), certificate error = TLS, 404/502/503 = HTTP.

---

### 2. One IP, many sites: SNI and Host

**My understanding**:
The DNS only brings me to the machine. One IP can host many sites, so the browser announces the name twice: in **SNI** (TLS, to pick the right certificate) and in the **`Host`** header (HTTP, to pick the right site). That's what an Ingress / Traefik routes on with `host:` rules, see [[k8s-ingress]].

---

### 3. What an observer sees

**My understanding**:

| Visible (ISP, café Wi-Fi) | Hidden |
|---|---|
| Domain name (DNS query ① + SNI ③) | Path (`/cart`), query string |
| Destination IP | Cookies, headers, forms |
| Size and timing of the traffic | Page content |

To also hide the domain: encrypted DNS (DoH / DoT, e.g. `1.1.1.1`) + **ECH** (Encrypted Client Hello, encrypts the SNI).

**HTTP/3**: TCP + TLS merged into **QUIC** over UDP, one round trip less. Same idea, fewer steps.

---

## 💻 Minimal Example

### Context
See each step for a real site.

### Code
```bash
# Every step with timings: DNS, TCP connect, TLS handshake, first byte
curl -so /dev/null https://arthurbernard.dev -w \
  'dns=%{time_namelookup}s tcp=%{time_connect}s tls=%{time_appconnect}s first_byte=%{time_starttransfer}s\n'

# Details of the handshake: SNI sent, TLS version, certificate
curl -v https://arthurbernard.dev 2>&1 | grep -E 'Connected|Established|SSL connection|subject:|> Host'
```

**Output**:
```text
dns=0.022s tcp=0.032s tls=0.172s first_byte=0.424s      # cumulative: each step waits for the previous one
* Established connection to arthurbernard.dev (63.176.8.218 port 443)   # ② TCP
* SSL connection using TLSv1.3 / TLS_AES_128_GCM_SHA256                  # ③ TLS
*   subject: CN=arthurbernard.dev                                        # certificate
> Host: arthurbernard.dev                                                # ④ HTTP
```

---

## 🧠 Retrieval Practice

<details>
<summary><strong>Q1:</strong> At which step does encryption start, and what's still visible before it?</summary>

**Answer**: In the middle of TLS, after the key exchange. Before: DNS query, IP, port, and the SNI (domain name).
</details>

<details>
<summary><strong>Q2:</strong> On the café Wi-Fi, I open `https://suiton.app/cart`. What can the Wi-Fi owner see?</summary>

**Answer**: `suiton.app` (DNS + SNI), the IP, traffic size and timing. Not `/cart`, cookies or content.
</details>

<details>
<summary><strong>Q3:</strong> `www.suiton.app` and `api.suiton.app` resolve to the same IP. How does the server know which one I want?</summary>

**Answer**: The browser sends the name in SNI (TLS) and in the `Host` header (HTTP); the reverse proxy routes on it.
</details>

<details>
<summary><strong>Q4:</strong> `curl` hangs then times out, no certificate error. Which step?</summary>

**Answer**: TCP: IP found but nothing answers on 443 (firewall, service down). A TLS problem would show a certificate / handshake error.
</details>

---

## 📊 Stats

```yaml
Total time: 3h
Mastery check: not yet  # claude-guide section 3, without notes or Claude
Used in:
```

**Sources**: [RFC 8446 - TLS 1.3](https://datatracker.ietf.org/doc/html/rfc8446) · [curl write-out variables](https://everything.curl.dev/usingcurl/verbose/writeout)

---

**Last update**: 2026-12-04
**Next review**: 2027-01-04 (+1 month)
