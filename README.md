<div align="center">

# 🧱 EIGRP Stub Routing

### `eigrp stub connected` · Controlling What a Spoke Advertises · Smaller Query Scope · Faster, Safer Convergence

![Cisco](https://img.shields.io/badge/Cisco-IOS%20Routers-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Protocol](https://img.shields.io/badge/Protocol-EIGRP%20AS%201-blue?style=for-the-badge)
![Stub](https://img.shields.io/badge/Stub-connected-brightgreen?style=for-the-badge)
![Routers](https://img.shields.io/badge/Routers-3-yellow?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Hub%20%26%20Spoke-purple?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-CCNA%20%2F%20CCNP-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

**Before: Router3 advertises everything · After: Router3 advertises only its connected routes**

</div>

---

## 📖 Table of Contents

[Overview](#-project-overview) · [Lab Snapshot](#-lab-snapshot) · [Before vs After](#-before-vs-after-the-key-result) · [Topology](#️-network-topology) · [Configuration](#️-configuration) · [Verification](#-verification--stage-by-stage) · [Stub Options](#-eigrp-stub-options-from-the-cli-help) · [How Stub Works](#-how-stub-routing-works) · [Command Breakdown](#-command-breakdown) · [Troubleshooting](#-troubleshooting-guide) · [Advanced](#-advanced-topics) · [Takeaways](#-key-takeaways) · [Challenges](#-challenges)

---

## 📌 Project Overview

In a hub-and-spoke network, a **spoke router** usually has only **one way out**. Yet by default EIGRP treats it like any other router: neighbors **send it queries** when a route is lost, and it may **re-advertise routes** it shouldn't. That wastes bandwidth, slows convergence and can cause **Stuck-In-Active (SIA)** problems.

**EIGRP stub routing** fixes this. A stub router tells its neighbors:

> *"Don't send me queries — and I will only advertise the route types I'm allowed to."*

In this lab **Router3** (the spoke) is configured as a stub with **`eigrp stub connected`**. Router2 (the hub) is used to **prove the effect**: before the change it receives Router3's connected routes, its **summary** and its **external (redistributed static)** route — after the change it receives **only the connected routes**.

---

## 📸 Lab Snapshot

| Item | Value |
|:-----|:------|
| 🌐 Routing protocol | **EIGRP AS 1** |
| 🖧 Routers | Router1 · Router2 (hub) · Router3 (stub spoke) |
| 🔗 Links | 1.1.1.0/24 (R1–R2, Fa0/0) · 2.1.1.0/24 (R2–R3, Fa3/0) |
| 🔁 Loopbacks | 10.1.1.1/32 · 20.1.1.1/32 · 30.1.1.1/32 |
| 📦 Already on Router3 | Manual summary `192.1.64.0/22` · static routes `192.1.65–68.0/24` |
| 🧱 Stub command | `eigrp stub connected` (on Router3) |
| 🔍 Proof | Router2's routing table **before vs after** |
| ⚡ Side effect seen | `Neighbor 2.1.1.1 is down: peer info changed` → `up: new adjacency` |

---

## 🔄 Before vs After (The Key Result)

> All rows below are routes **learned by Router2 from Router3** (`show ip route` on Router2).

| Route from Router3 | 🔴 Before stub | 🟢 After `eigrp stub connected` |
|:-------------------|:--------------:|:------------------------------:|
| `30.1.1.1/32` (loopback, connected) | ✅ `D [90/156160]` | ✅ `D [90/156160]` |
| `100.100.100.0/24` (LAN, connected) | ✅ `D [90/30720]` | ✅ `D [90/30720]` |
| `192.1.64.0/22` (**summary**) | ✅ `D [90/30720]` | ❌ **gone** |
| `192.1.68.0/24` (**redistributed static**) | ✅ `D EX [170/30720]` | ❌ **gone** |

```
   BEFORE                                           AFTER  (eigrp stub connected)
   ┌───────────┐  connected ✔                       ┌───────────┐  connected ✔
   │ Router3   │  summary   ✔  ───────► Router2     │ Router3   │  summary   ✘  ───────► Router2
   │           │  external  ✔                       │  (stub)   │  external  ✘
   └───────────┘                                    └───────────┘
```

> 🎯 **Result:** the stub setting **filters Router3's advertisements to connected routes only**, and signals Router2 that Router3 is a stub.

---

## 🎯 Objectives

- ✅ Understand **why stub routing** exists (hub-and-spoke, query scope, SIA)
- ✅ Configure **`eigrp stub connected`** on a spoke router
- ✅ Explore every stub option with the CLI help (`?`)
- ✅ Capture the **before** and **after** routing tables on the hub
- ✅ Observe the **neighbor reset** (`peer info changed`) when the stub setting changes
- ✅ Confirm the **summary and external routes stop being advertised**
- ✅ Learn which options to use when the spoke **must** advertise more

---

## 🗺️ Network Topology

```
   L1 10.1.1.1/32           L2 20.1.1.1/32                    L3 30.1.1.1/32
        │                        │                                │
   ┌─────────┐ fa0/0     fa0/0 ┌─────────┐ fa3/0         fa3/0 ┌─────────┐
   │ Router1 ├─────────────────┤ Router2 ├─────────────────────┤ Router3 │
   └─────────┘      1.1.1.0/24 └─────────┘          2.1.1.0/24 └────┬────┘
                                  HUB                       🧱 STUB (spoke)
                                                            │
                                          eigrp stub connected
                                          ip summary-address eigrp 1 192.1.64.0 255.255.252.0
                                          ip route 192.1.65.0 255.255.255.0 2.1.1.1
                                          ip route 192.1.66.0 255.255.255.0 2.1.1.1
                                          ip route 192.1.67.0 255.255.255.0 2.1.1.1
                                          ip route 192.1.68.0 255.255.255.0 2.1.1.1
```

![Topology](images/topology.png)

> 📝 The static routes written on the drawing have typing errors. The routes actually configured are `192.1.65.0` to `192.1.68.0` with mask `255.255.255.0`, as Router3's routing table shows.

### 📋 Addressing (from the outputs)

| Device | Interface | IP Address | Notes |
|:------:|:---------:|:----------:|:------|
| **Router1** | Fa0/0 | 1.1.1.1/24 | Link to Router2 |
| **Router1** | Loopback | 10.1.1.1/32 | |
| **Router2** | Fa0/0 | 1.1.1.2/24 | Link to Router1 |
| **Router2** | Fa3/0 | 2.1.1.1/24 | Link to Router3 |
| **Router2** | Loopback1 | 20.1.1.1/32 | |
| **Router3** | Fa3/0 | 2.1.1.2/24 | Link to Router2 |
| **Router3** | Fa0/0 | 100.100.100.1/24 | Connected network |
| **Router3** | Loopback1 | 30.1.1.1/32 | |

---

## ⚙️ Configuration

### 🔹 On Router3 (the stub)

```bash
router eigrp 1
 eigrp stub connected
do write memory
```

> 💡 The summary address and the four static routes were already in place from the previous (summarization) lab — this lab **adds the stub setting on top**.

### 🔹 Nothing to change on Router2 (hub)

The hub automatically recognizes Router3 as a stub from the **peer information exchanged in EIGRP hellos**.

<details>
<summary><b>📜 Click to see the CLI session exactly as typed on Router3</b></summary>

```
R3(config)# router eigrp 1
R3(config-router)# eigrp stub connected
*Oct 30 14:28:00.199: %DUAL-5-NBRCHANGE: EIGRP-IPv4 1: Neighbor 2.1.1.1 (FastEthernet3/0) is down: peer info changed
*Oct 30 14:28:00.703: %DUAL-5-NBRCHANGE: EIGRP-IPv4 1: Neighbor 2.1.1.1 (FastEthernet3/0) is up: new adjacency
```

**Saving and exploring the options**
```
R3(config-router)# do wr
Warning: Attempting to overwrite an NVRAM configuration previously written
by a different version of the system image.
Overwrite the previous NVRAM configuration?[confirm]
Building configuration...
[OK]

R3(config-router)# eigrp stub ?
  connected    Do advertise connected routes
  leak-map     Allow dynamic prefixes based on the leak-map
  receive-only Set receive only neighbor
  redistributed Do advertise redistributed routes
  static       Do advertise static routes
  summary      Do advertise summary routes
  <cr>
```

> The NVRAM warning is harmless: the saved config came from a different IOS image version — press Enter to confirm.

</details>

---

## ✅ Verification — Stage by Stage

### 🟡 Stage 1: Baseline — Router3's Own Routing Table

```
R3# show ip route
D       1.1.1.0 [90/30720] via 2.1.1.1, 00:00:26, FastEthernet3/0        ◄── learned from the hub
C       2.1.1.0/24 is directly connected, FastEthernet3/0
D       10.1.1.1 [90/158720] via 2.1.1.1, 00:00:26, FastEthernet3/0
D       20.1.1.1 [90/156160] via 2.1.1.1, 00:00:26, FastEthernet3/0
C       30.1.1.1 is directly connected, Loopback1
C       100.100.100.0/24 is directly connected, FastEthernet0/0
D       100.100.150.0/24 [90/33280] via 2.1.1.1, 00:00:26, FastEthernet3/0
D       192.1.64.0/22 is a summary, 00:17:50, Null0                      ◄── 📦 local summary
S       192.1.65.0/24 [1/0] via 2.1.1.1
S       192.1.66.0/24 [1/0] via 2.1.1.1
S       192.1.67.0/24 [1/0] via 2.1.1.1
S       192.1.68.0/24 [1/0] via 2.1.1.1
```

🧠 **What this shows:** Router3 owns **connected networks, a summary and four static routes** — and it still **learns everything from the hub**. A stub **limits what it advertises, not what it receives**.

---

### 🔴 Stage 2: BEFORE the Stub — Router2 Sees Everything

```
R2# show ip route
C       1.1.1.0/24 is directly connected, FastEthernet0/0
C       2.1.1.0/24 is directly connected, FastEthernet3/0
D       10.1.1.1 [90/156160] via 1.1.1.1, 00:18:21, FastEthernet0/0
C       20.1.1.1 is directly connected, Loopback1
D       30.1.1.1 [90/156160] via 2.1.1.2, 00:01:03, FastEthernet3/0       ◄── connected (loopback)
     100.0.0.0/24 is subnetted, 2 subnets
D       100.100.100.0 [90/30720] via 2.1.1.2, 00:01:03, FastEthernet3/0   ◄── connected (LAN)
D       100.100.150.0 [90/30720] via 1.1.1.1, 00:18:21, FastEthernet0/0
D       192.1.64.0/22 [90/30720] via 2.1.1.2, 00:01:03, FastEthernet3/0   ◄── 📦 SUMMARY from Router3
D EX    192.1.68.0/24 [170/30720] via 2.1.1.2, 00:01:03, FastEthernet3/0  ◄── 🌐 EXTERNAL (redistributed static)
```

---

### 🔵 Stage 3: Apply the Stub on Router3

```
R3(config)# router eigrp 1
R3(config-router)# eigrp stub connected
*Oct 30 14:28:00.199: %DUAL-5-NBRCHANGE: EIGRP-IPv4 1: Neighbor 2.1.1.1 (FastEthernet3/0) is down: peer info changed   ◄── 🔄
*Oct 30 14:28:00.703: %DUAL-5-NBRCHANGE: EIGRP-IPv4 1: Neighbor 2.1.1.1 (FastEthernet3/0) is up: new adjacency        ◄── ✅
```

🧠 **What this shows:** the adjacency **resets for about half a second** (14:28:00.199 → 14:28:00.703) so the two routers can **exchange the new "stub" peer information**, then it comes straight back.

---

### 🟢 Stage 4: AFTER the Stub — Router2 Sees Only Connected Routes ⭐

```
R2# show ip route
C       1.1.1.0/24 is directly connected, FastEthernet0/0
C       2.1.1.0/24 is directly connected, FastEthernet3/0
D       10.1.1.1 [90/156160] via 1.1.1.1, 00:20:14, FastEthernet0/0
C       20.1.1.1 is directly connected, Loopback1
D       30.1.1.1 [90/156160] via 2.1.1.2, 00:00:50, FastEthernet3/0       ◄── ✅ connected (loopback) — still advertised
     100.0.0.0/24 is subnetted, 2 subnets
D       100.100.100.0 [90/30720] via 2.1.1.2, 00:00:50, FastEthernet3/0   ◄── ✅ connected (LAN) — still advertised
D       100.100.150.0 [90/30720] via 1.1.1.1, 00:20:14, FastEthernet0/0
                                                                          ◄── ❌ 192.1.64.0/22 summary — GONE
                                                                          ◄── ❌ 192.1.68.0/24 external — GONE
```

🧠 **What this shows**

| Route | Why it stayed / disappeared |
|:------|:----------------------------|
| `30.1.1.1/32`, `100.100.100.0/24` | **Connected** on Router3 → allowed by `eigrp stub connected` |
| `192.1.64.0/22` | A **summary** route → blocked (needs `eigrp stub summary`) |
| `192.1.68.0/24` | A **redistributed static** route → blocked (needs `eigrp stub redistributed`/`static`) |

---

### 🧾 Evidence Summary

| # | Screenshot | What it proves |
|:-:|:-----------|:---------------|
| 1 | Router3 CLI help `eigrp stub ?` | The six stub options: connected, leak-map, receive-only, redistributed, static, summary |
| 2 | Router3 `show ip route` | Router3 owns connected, summary and static routes and learns the rest from the hub |
| 3 | Router2 `show ip route` (before) | Router2 sees connected **+ summary + external** routes from Router3 |
| 4 | Router3 `eigrp stub connected` + logs | Neighbor reset: `peer info changed` → `new adjacency` |
| 5 | Router2 `show ip route` (after) | Only **connected** routes from Router3 remain |
| 6 | Topology | Linear 3-router chain with Router3's summary/static configuration |

### 🔎 More Checks to Run

```bash
show ip eigrp neighbors detail   # on Router2: "Stub Peer Advertising ( CONNECTED ) Routes"
show ip protocols                # on Router3: "EIGRP stub, connected"
show running-config | section eigrp   # on Router3: eigrp stub connected
ping 100.100.100.1               # from Router1: connected network behind the stub still reachable
```

---

## 🧱 EIGRP Stub Options (From the CLI Help)

```
R3(config-router)# eigrp stub ?
  connected      Do advertise connected routes
  leak-map       Allow dynamic prefixes based on the leak-map
  receive-only   Set receive only neighbor
  redistributed  Do advertise redistributed routes
  static         Do advertise static routes
  summary        Do advertise summary routes
  <cr>
```

| Option | What the stub advertises | Typical use |
|:-------|:-------------------------|:------------|
| *(no keyword)* `eigrp stub` | **Connected + summary** (default) | Standard spoke |
| `connected` | Only **connected** networks | ✅ *This lab* — simple spoke LAN |
| `summary` | Manual/auto **summary** routes | Spoke with summarized LANs |
| `static` | **Static** routes | Spoke with static routes to advertise |
| `redistributed` | **Redistributed** routes | Spoke running another protocol |
| `receive-only` | **Nothing** — only receives | Isolated / pure client site |
| `leak-map` | Extra **specific prefixes** you choose | Fine-grained exceptions |

> 🔧 Options can be **combined**, e.g. `eigrp stub connected summary static`.

---

## 🔍 How Stub Routing Works

```
 1. Router3 is configured:           eigrp stub connected
 2. Router3 → Router2 (hello):       "I am a STUB, I advertise: CONNECTED"
 3. Router2 remembers:               "Don't query this neighbor. Expect only connected routes."
 4. A route disappears in the network:
        WITHOUT stub → Router2 sends QUERY to Router3 (waits for reply)  ⏳
        WITH stub    → Router2 skips Router3 completely                  ⚡
```

### ✅ Benefits

| Benefit | Explanation |
|:--------|:------------|
| 🔍 **Smaller query scope** | Queries are never sent to the stub |
| ⚡ **Faster convergence** | No waiting for replies from the spoke |
| 🛡️ **Fewer SIA events** | A slow or unreachable spoke can't stall the hub |
| 🚫 **No transit routing** | The stub can't become an accidental path between other sites |
| 📉 **Less advertisement** | Only the allowed route types are sent |

### ⚠️ Trade-off

Anything the stub **doesn't advertise is unreachable** from the rest of the network — here, `192.1.64.0/22` and `192.1.68.0/24` are no longer visible to Router1 and Router2.

---

## 🧩 Command Breakdown

```
router eigrp 1
 eigrp stub connected
   │    │     │
   │    │     └── route type(s) the stub is allowed to advertise
   │    └──────── stub mode
   └───────────── EIGRP process command (configured under "router eigrp")
```

| Fact | Detail |
|:-----|:-------|
| Configured on | The **spoke** router (not the hub) |
| Scope | Per EIGRP process, applies to **all neighbors** |
| Changing it | **Resets adjacencies** briefly (`peer info changed`) |
| Affects what it *learns*? | ❌ No — only what it **advertises** |
| Requires hub config? | ❌ No — the hub detects stub status automatically |

---

## 🧰 Troubleshooting Guide

| Symptom | Likely Cause | Fix |
|:--------|:-------------|:----|
| Networks behind the stub vanished | Stub keyword too restrictive (`connected` only) | Add `summary`, `static` or `redistributed` |
| Summary route not visible on the hub | `eigrp stub connected` blocks summaries | Use `eigrp stub connected summary` |
| Redistributed/static route missing remotely | Same — not allowed by the stub | Add `redistributed` and/or `static` |
| Brief neighbor flap after changing stub | **Expected** — peer info is being re-exchanged | Wait about a second |
| Stub router not receiving routes | `receive-only` or no neighbors | Check `show ip eigrp neighbors` |
| NVRAM overwrite warning on `write` | Config saved by a different IOS image | Press **Enter** to confirm |
| Hub still queries the spoke | Stub not configured/recognized | `show ip eigrp neighbors detail` on the hub |

---

## 🚀 Advanced Topics

### 🔹 Combine stub options

```bash
router eigrp 1
 eigrp stub connected summary
```
Advertise connected networks **and** the manual summary `192.1.64.0/22`.

### 🔹 Let specific routes through with a leak-map

```bash
ip prefix-list LEAK seq 5 permit 192.1.68.0/24
route-map STUB-LEAK permit 10
 match ip address prefix-list LEAK
router eigrp 1
 eigrp stub connected leak-map STUB-LEAK
```

### 🔹 Stub + summary = the classic spoke design

Spokes summarize their LANs to the hub (`ip summary-address eigrp`) and run `eigrp stub connected summary`. The hub keeps a **small table**, **queries never reach the spokes**, and a flapping spoke LAN stays **hidden**.

### 🔹 Receive-only sites

```bash
router eigrp 1
 eigrp stub receive-only
```
The router **learns all routes but advertises none** — not even its connected networks.

---

## 🎓 Key Takeaways

1. 🔸 A **stub router** tells neighbors **not to send it queries**
2. 🔸 `eigrp stub connected` allows **only connected routes** to be advertised
3. 🔸 The **default** `eigrp stub` = **connected + summary**
4. 🔸 Summary, static and redistributed routes need **explicit keywords**
5. 🔸 The hub (Router2) lost the **summary** and **external** routes after the change
6. 🔸 A stub limits what it **advertises**, not what it **receives**
7. 🔸 Changing the stub setting **resets the adjacency** briefly (`peer info changed`)
8. 🔸 Stub routing gives **smaller query scope, faster convergence, fewer SIA events**
9. 🔸 Verify with **before/after routing tables** and `show ip eigrp neighbors detail`

---

## 🧪 Challenges

1. Change to `eigrp stub connected summary` — does `192.1.64.0/22` return on Router2?
2. Add `static` and `redistributed` — does `192.1.68.0/24` come back? As what route code?
3. Try `eigrp stub receive-only` — what does Router2 learn from Router3?
4. Shut down Router3's LAN and compare the **query behavior** with and without stub
5. Build a leak-map that lets only `192.1.68.0/24` through the stub
6. Run `show ip eigrp neighbors detail` on Router2 for each stub setting and compare

---

## 📁 Repository Structure

```
📦 EIGRP-Stub-Routing
 ┣ 📜 README.md
 ┣ 📂 images
 ┃ ┣ 🖼️ topology.png
 ┃ ┣ 🖼️ 01-stub-options-help.png
 ┃ ┣ 🖼️ 02-router3-routing-table.png
 ┃ ┣ 🖼️ 03-router2-before-stub.png
 ┃ ┣ 🖼️ 04-router3-eigrp-stub-connected.png
 ┃ ┗ 🖼️ 05-router2-after-stub.png
 ┗ 📦 _Exports_unetlab_export-20261030-153220.zip (EVE-NG lab)
```

---

## 🔗 EIGRP Lab Series

| # | Lab |
|:-:|:----|
| 1 | EIGRP Successor – Single Path |
| 2 | EIGRP Successor – 2 Paths |
| 3 | EIGRP Unequal-Cost Load Balancing & Variance |
| 4 | EIGRP MD5 Authentication |
| 5 | EIGRP Metric Calculation |
| 6 | EIGRP Redistribution |
| 7 | EIGRP Route Summarization |
| 8 | EIGRP Plain vs MD5 Authentication |
| 9 | **EIGRP Stub Routing** ◄── *you are here* |

`EIGRP` · `Stub Routing` · `Hub and Spoke` · `Query Scope` · `SIA` · `Route Filtering` · `Convergence`

---

## 📸 Screenshots

**Stub options help**

![Stub options help](images/01-stub-options-help.png)

**Router3 routing table**

![Router3 routing table](images/02-router3-routing-table.png)

**Router2 before stub**

![Router2 before stub](images/03-router2-before-stub.png)

**Router3 EIGRP stub connected**

![Router3 EIGRP stub connected](images/04-router3-eigrp-stub-connected.png)

**Router2 after stub**

![Router2 after stub](images/05-router2-after-stub.png)

---

## 👨‍💻 Author

**Maaz Khan**
CCNA-Certified Network & NOC Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-maazkhanms-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maazkhanms)
[![GitHub](https://img.shields.io/badge/GitHub-Maazkhan7-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Maazkhan7)

---

<div align="center">

⭐ **If this lab helped you, please star the repository!** ⭐

*Part of my ongoing networking lab series — routing, switching, security & more.*

</div>
