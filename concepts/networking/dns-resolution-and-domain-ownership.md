---
tags:
  - concept
  - networking
  - dns
  - status/learning
created: 2026-12-04
difficulty: 2
time-to-learn: 3h
---

<!-- time-to-learn = the (Xh) shown for this concept in every MOC (keep them equal) -->

# Networking - DNS Resolution & Domain Ownership

**Prerequisites**: [[networking-fundamentals]]
**Related to**: [[cloudflare-dns-proxied-records-and-placeholders]], [[request-lifecycle-dns-tcp-tls-http]]

---

## 🎯 TL;DR (30 seconds)

Four roles, often blurred into one: the **registry** (one official directory per TLD: `.app`, `.fr`, `.com`), the **registrar** (where I pay for the name, the only one allowed to write my line in the registry), the **DNS host** (holds my sign with my records: `A`, `CNAME`, `TXT`...), the **site host** (the machine that actually runs the site). A **recursive resolver** does the lookup for me and caches every answer.

**Analogy**: registry = the **land registry (cadastre)**, registrar = the **notary**. I can't edit the land registry myself, I go through the notary. The land registry says "this plot belongs to Arthur", the sign says "Suiton Shop → 12 Lilac Street", and the building at 12 Lilac Street is the site host.

---

## 🤔 When to Use?

### ✅ Good for
1. **Buying a domain / switching DNS host**: know what to change and where (NS at the registrar, records at the DNS host).
2. **"I changed the DNS and nothing happens"**: know which cache is still serving the old answer, and for how long (TTL).

### ❌ Bad for
- **What the orange cloud does with the traffic** → [[cloudflare-dns-proxied-records-and-placeholders]]

---

## 📚 Key Concepts

### 1. The four roles

**My understanding**:
- I can't declare myself owner of a name: a name must be unique worldwide, so there is one official directory per TLD, and only accredited registrars can write in it.
- I mostly pay the registry (wholesale price) + a small ICANN fee + the registrar's margin (Cloudflare sells at cost).
- At the registrar I only set **where my sign is** (the `NS` = Name Servers). The registrar does not relay my record changes.
- I edit the sign **directly at the DNS host**.
- By default the registrar is also the DNS host (free), which is why it looks like one single thing.
- I can host my sign myself (BIND, PowerDNS), but if my DNS server goes down, my site can't be found.

**Why important**:
Switching DNS host to get its features (e.g. Cloudflare protection) = change the `NS` at the registrar, the domain stays there.

**Exception**: most registrars let me point the `NS` anywhere. Known exception: **Cloudflare Registrar**, which forces Cloudflare DNS (to use another DNS host I must transfer the domain out). Not an exhaustive list: some site builders or bundles also lock it, check before buying.

| Role | Does what | Examples |
|---|---|---|
| Registry | Directory of one TLD | Google Registry (`.app`, `.dev`), Afnic (`.fr`), Verisign (`.com`) |
| Registrar | Sells me the name, declares my NS | OVH, Cloudflare, Namecheap |
| DNS host | Holds the sign | Registrar by default, Cloudflare, Route 53, NS1 |
| Site host | Runs the site | Hetzner, Netlify, AWS |

---

### 2. Resolution: who asks whom

**My understanding**:
My machine asks **one** question to the **recursive resolver** (my ISP's, or `1.1.1.1`): "give me the IP of `suiton.app`". The resolver then does the walk itself, one server at a time:

1. Asks a **root server** → "not me, for `.app` go ask these registry servers" (a referral).
2. Asks the **TLD registry** → "not me, for `suiton.app` go ask these NS".
3. Asks the **DNS host** (authoritative) → "yes, it's `1.2.3.4`".
4. The resolver gives the answer back to me, and my browser connects **directly** to the site host.

`──►` = question, `◄──` = answer, always back to the resolver:

```text
 My machine          Resolver               Root (.)            .app registry        DNS host
 (browser)           (ISP / 1.1.1.1)        a..m.root-servers   (Google Registry)    (my sign, e.g. NS1)
     │                    │                      │                    │                    │
 ①   │── suiton.app ? ──►│                      │                    │                    │
     │                    │                      │                    │                    │
 ②   │                    │── suiton.app ? ─────►│                    │                    │
 ③   │                    │◄── "not me, for ─────│                    │                    │
     │                    │    .app go ask        │                    │                    │
     │                    │    Google Registry"   │                    │                    │
     │                    │                      │                    │                    │
 ④   │                    │── suiton.app ? ──────────────────────────►│                    │
 ⑤   │                    │◄── "not me, go ask NS1" ──────────────────│                    │
     │                    │                      │                    │                    │
 ⑥   │                    │── suiton.app ? ───────────────────────────────────────────────►│
 ⑦   │                    │◄── "A = 1.2.3.4 (TTL 120s)" ───────────────────────────────────│
     │                    │                      │                    │                    │
     │              [cache: .app→Google 48h, suiton.app→NS1 3h, IP 120s]                   │
     │                    │                      │                    │                    │
 ⑧   │◄── 1.2.3.4 ────────│                      │                    │                    │
     │
 ⑨   │════════ direct HTTPS connection ════════►  Site host (1.2.3.4, e.g. Hetzner)
         (no DNS server in the loop anymore)
```

- ③ ⑤ ⑦ come back to the resolver, never to the previous step: the servers never talk to each other.
- ⑧ is the only answer back to me: one question (①), one answer.
- Next lookup of `suiton.app` within 120s: ① → ⑧ straight from cache. `other.app`: skips the root, starts at ④.
- Proxied record (orange cloud): ⑦ returns a Cloudflare IP, so ⑨ goes through Cloudflare.
- ⑨ in detail (TCP → TLS → HTTP): [[request-lifecycle-dns-tcp-tls-http]]

Each answer goes **straight back to the resolver**, never through the previous hops: the root never learns the final IP, it only said "go there". The resolver is the only one that comes back to me.

The resolver caches **every step**: the `.app` servers stay cached for days, so in practice it rarely asks the root, it often jumps straight to step 2 or 3.

**Root vs resolver**: the **root** (13 server sets, `a` to `m.root-servers.net`) only knows one thing: where each TLD's servers are. It's a fixed step in the walk, my machine never talks to it. The **resolver** is the one doing the walk and keeping the cache; my machine is configured to use it (DHCP, `/etc/resolv.conf`).

**Root ≠ root domain**: the DNS **root** = the level above every TLD. A name reads right to left, like an address read from the country down: `suiton.app` = root → `app` → `suiton`. The root has no name; technically it's written as a final dot (`suiton.app.`) that browsers hide. The root servers hold that level: the list of all TLDs. A **root domain** ("domaine racine", apex, naked domain) = `suiton.app` itself, without subdomain. Same word, unrelated things: the apex is what [[cloudflare-dns-proxied-records-and-placeholders]] means by "apex".

**Mental model**: I ask my assistant (resolver) once: "address of Suiton Shop?". The assistant calls the root ("for `.app`, call this registry"), then the registry ("call this DNS host"), then the DNS host ("12 Lilac Street"). Each one answers the assistant on the phone, not each other. The assistant writes everything in a notebook (cache) and tells me. The notary (registrar) is not part of the call chain: it only wrote my line in the registry when I bought the name.

**Why important**:
The DNS host never sees the site's traffic, it only answers the address question. Exception: the Cloudflare proxy (orange cloud), which answers with Cloudflare's IP and puts itself in the middle on purpose.

---

### 3. Pull + cache = "propagation"

**My understanding**:
Nothing is pushed to anyone when I change the sign: it's pull, not push. Resolvers read the sign when they need it and keep the answer for its **TTL**. "DNS propagation" is just caches expiring.

Two different TTLs depending on what I change:
- **A record** (on the sign): TTL set by me at the DNS host, often short (e.g. 120s).
- **NS change** (at the registrar): TTL set by the **registry**, not me. `.dev` = 3h, `.com` = 48h. Old NS keep answering until it expires, so keep the old DNS host's records up during the switch.

---

### 4. What's on the sign

| Record | Means |
|---|---|
| `A` / `AAAA` | name → IP (v4 / v6) |
| `CNAME` | name → another name (alias) |
| `MX` | where to send the domain's mail |
| `TXT` | free text (prove the domain is mine, SPF/DKIM for mail) |
| `NS` | which servers are authoritative |

**A / AAAA = the only records that link a name to an IP.** Everything else (CNAME, MX, TXT, NS) never gives an IP directly.

```text
suiton.app       A      35.157.26.135    # one line = one IP
suiton.app       A      63.176.8.218     # 2nd server: client picks one, the other is a backup
suiton.app       AAAA   2a01:4f8::1      # same idea, IPv6 format
www.suiton.app   CNAME  suiton.app       # "go ask suiton.app"
api.suiton.app   CNAME  suiton.app       # other name, same target: allowed
```

- **A / AAAA**: one line per IP. Same IP twice on one name = useless (it's a set). One IP for many names = normal (one server, many sites).
- **CNAME**: a redirect to another name, which must end on an A / AAAA, otherwise no IP.
  - **One CNAME per name, and nothing else on that name** (no A, no MX): it's either "go elsewhere" or "here's my info", never both. That's why the apex can't be a CNAME: it must carry `NS`.
  - **Many names can point to the same target.**
- **Why CNAME if everything lands on the same IP?**
  - The server still knows which name was asked (SNI / `Host`) and routes it, like `host:` rules in [[k8s-ingress]]: same building, different shops.
  - Server changes IP → edit **one** A, every CNAME follows.
  - Point to a service whose IP I don't control (`www CNAME suiton.netlify.app`): they keep their A up to date.

**What happens after the IP**: TCP, TLS, HTTP and where encryption starts → [[request-lifecycle-dns-tcp-tls-http]]

---

## 💻 Minimal Example

### Context
Find who plays which role for a domain, and watch the resolution walk.

### Code
```bash
# The registrar (the notary)
whois arthurbernard.dev | grep -i registrar

# Who hosts the sign (DNS host)
dig NS arthurbernard.dev +short

# The whole walk: dig plays the resolver itself, root → TLD → DNS host
dig +trace +nodnssec arthurbernard.dev
```

**Output** (`+trace`, trimmed):
```text
.                   86398   NS  a.root-servers.net.                  # 1. root servers
dev.                172800  NS  ns-tld1.charlestonroadregistry.com.  # 2. root says: .dev registry (Google)
arthurbernard.dev.  10800   NS  dns1.p07.nsone.net.                  # 3. registry says: my DNS host (NS1), 3h
arthurbernard.dev.  120     A   35.157.26.135                        # 4. DNS host says: the IP, 120s
```

---

## 🧠 Retrieval Practice

<details>
<summary><strong>Q1:</strong> I bought my domain at OVH but I want Cloudflare protection. What do I change, and where? Same question if I bought it at Cloudflare and want Route 53.</summary>

**Answer**: OVH (registrar): replace the `NS` with Cloudflare's, then manage the whole sign at Cloudflare; the domain stays at OVH. Bought at Cloudflare: impossible as is, Cloudflare Registrar forces Cloudflare DNS, I must transfer the domain to another registrar first.
</details>

<details>
<summary><strong>Q2:</strong> In a resolution, does the TLD registry's answer go back through the root server?</summary>

**Answer**: No. The resolver asks each server itself and each one answers the resolver directly. The root only gave a referral, it never sees the final IP.
</details>

<details>
<summary><strong>Q3:</strong> I changed an `A` record, some users still reach the old server. Why?</summary>

**Answer**: DNS is pull + cache: resolvers keep the old answer until its TTL expires.
</details>

<details>
<summary><strong>Q4:</strong> `www` and `api` are both CNAME to `suiton.app`. Why not just put the A directly on each?</summary>

**Answer**: Works too, but the IP change then means editing every A. With CNAME: edit the apex A once, all follow. The server still tells `www` from `api` via SNI / `Host`.
</details>

<details>
<summary><strong>Q5:</strong> I switched NS from OVH to Cloudflare 1h ago on a `.com`. Can I delete the records at OVH?</summary>

**Answer**: No. The NS delegation TTL is set by the registry (`.com` = 48h), some resolvers still ask OVH's servers. Keep them until it expires.
</details>

---

## 📊 Stats

```yaml
Total time: 3h
Mastery check: not yet  # claude-guide section 3, without notes or Claude
Used in:
```

**Sources**: [Cloudflare - What is DNS](https://www.cloudflare.com/learning/dns/what-is-dns/) · [Cloudflare Registrar FAQ](https://developers.cloudflare.com/registrar/faq/)

---

**Last update**: 2026-12-04
**Next review**: 2027-01-04 (+1 month)
