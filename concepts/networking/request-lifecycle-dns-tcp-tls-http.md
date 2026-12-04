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

**Analogy**: sending a **letter**. DNS = **look up the address**, TCP = **check someone receives mail there**, TLS = **seal the envelope**, HTTP = **the letter inside**. The envelope still shows the building address (IP) and the recipient's name (SNI): one building, many recipients. Nobody can read the letter.

---

## 🤔 When to Use?

### ✅ Good for
1. **Debugging "the site doesn't load"**: find which step fails (no IP? port closed? certificate error? HTTP 5xx?).
2. **Knowing what's private**: what the ISP (Internet Service Provider: Orange, Free, SFR...) / café Wi-Fi can and can't see.

### ❌ Bad for
- **Who owns the domain / where the DNS lives** → [[dns-resolution-and-domain-ownership]]

---

## 📚 Key Concepts

### 1. The four steps

**My understanding**:

```mermaid
sequenceDiagram
    participant B as Browser
    participant D as Resolver
    participant S as Server 1.2.3.4
    rect rgba(127, 127, 127, 0.15)
    Note over B,S: in clear, an observer sees this
    B->>D: ① DNS (UDP 53) IP of suiton.app ?
    D-->>B: 1.2.3.4
    B->>S: ② TCP SYN (port 443)
    S-->>B: SYN-ACK
    B->>S: ACK
    B->>S: ③ TLS ClientHello + SNI suiton.app
    S-->>B: ServerHello + key exchange
    end
    Note over B,S: ★ encryption starts here
    rect rgba(46, 160, 67, 0.15)
    Note over B,S: encrypted, an observer sees nothing
    S-->>B: certificate (encrypted in TLS 1.3)
    B->>S: ④ HTTP GET /cart + Host + cookies
    S-->>B: 200 OK + page
    end
```

DNS is in clear unless DoH / DoT. IP and port stay visible: they're needed to route the packets.

**Why important**:
Each step fails differently: no IP = DNS, timeout = TCP (firewall, port), certificate error = TLS, 404/502/503 = HTTP.

---

### 2. One IP, many sites: SNI and Host

**My understanding**:
The DNS only brings me to the machine. One IP can host many sites, so the browser announces the name twice: in **SNI** (TLS, to pick the right certificate) and in the **`Host`** header (HTTP, to pick the right site). That's what an Ingress / Traefik routes on with `host:` rules, see [[k8s-ingress]].

**SNI** (Server Name Indication) = the domain name the browser writes in its very first TLS message (ClientHello). Why in clear: each site on the IP has its own certificate, and the server must pick the right one **before** encryption exists. The `Host` header comes too late: it's inside the encrypted HTTP. Chicken and egg, so SNI travels in clear (unless ECH).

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
