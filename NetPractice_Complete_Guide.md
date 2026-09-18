# NetPractice — The Complete Guide (From Zero to Finished)


This guide assumes you know **nothing** about networking. It starts with the pure theory, builds every concept step by step, and ends with a repeatable method for solving all 10 NetPractice levels. Read it top to bottom. Nothing here requires prior knowledge.

---


# PART 0 — What is NetPractice and what do you actually have to do?

NetPractice is a puzzle game about networking. You open a web page that shows a **diagram of a small network** (computers, routers, switches connected by cables). The network is **broken** on purpose. Some fields in the diagram are editable (white boxes), and your job is to type the correct numbers into them so that the network "works" — meaning a packet of data can travel from one machine to another successfully.

Concretely, for the project you must:

1. Run the interface (`run.sh`, or manually `python3 -m http.server 49242` then open `http://localhost:49242`).
2. **Enter your intranet login** in the interface (very important — it personalizes and validates your config).
3. Solve **10 levels**.
4. For each level, click **"Get my config"** to download that level's config file.
5. Put all **10 config files at the root of your Git repository**.
6. Write a `README.md` (requirements listed at the end of this guide).
7. At defense, you'll solve **3 random levels** by hand, no external tools (a basic calculator like `bc` is the only thing tolerated).

So the real skill you must master is: **being able to look at IP addresses and subnet masks and figure out, by hand, whether two machines can talk to each other, and what values make them able to.**

Everything below teaches you exactly that.

---

# PART 1 — The absolute basics: what is a network?

## 1.1 Why networks exist

A **network** is two or more devices connected so they can exchange data. Your laptop talking to a website, your phone printing to a printer, two computers sharing a file — all networking.

The devices that participate are called **hosts** (computers, phones, servers — anything that is an *endpoint* of communication) and **intermediary devices** (routers and switches — things that *move* data between hosts).

## 1.2 Data travels in packets

Data is not sent as one giant blob. It's chopped into small chunks called **packets**. Each packet is like an envelope: it carries the data *plus* addressing information — who sent it (source address) and who should receive it (destination address).

The whole networking game is about **addressing**: making sure each packet knows where it's going and that every device along the way knows how to forward it toward the destination.

## 1.3 The two addresses every device has

Every network interface has (at least) two kinds of address:

- **MAC address** — a hardware address burned into the network card (like `00:1A:2B:3C:4D:5E`). It's used for communication *within a single local network segment*. You mostly don't touch this in NetPractice.
- **IP address** — a logical, configurable address (like `192.168.1.10`). This is what NetPractice is all about. IP addresses can be changed, and they're used to route data across different networks.

Think of it this way: the **MAC address** is like your exact physical desk in an office. The **IP address** is like your mailing address that the postal system uses to route letters to your building and city.

---

# PART 2 — The OSI Model (the theory the project asks you to know)

The **OSI model** (Open Systems Interconnection) is a way of describing networking as **7 layers**, each responsible for one job. It's a mental map. Data moving "down" the layers on the sending machine gets wrapped in more and more headers (encapsulation), travels across the wire, then moves "up" the layers on the receiving machine getting unwrapped (decapsulation).

You do **not** need to master all 7 for NetPractice, but the project's README explicitly wants you to reference OSI, and understanding Layers 2 and 3 is essential to the puzzles.

## 2.1 The 7 layers (top = closest to the user, bottom = closest to the wire)

| # | Layer | Job (in plain words) | Example units / things |
|---|-------|----------------------|------------------------|
| 7 | **Application** | The software the user interacts with; defines how apps talk. | HTTP, DNS, FTP, email |
| 6 | **Presentation** | Formats/encrypts/compresses data so both sides understand it. | TLS/SSL encryption, JPEG, ASCII |
| 5 | **Session** | Opens, manages, and closes conversations between two apps. | Session setup/teardown |
| 4 | **Transport** | Reliable (or fast) end-to-end delivery; splits data into segments; ports. | **TCP**, **UDP**, port numbers |
| 3 | **Network** | **Logical addressing and routing between different networks.** | **IP addresses**, **routers** |
| 2 | **Data Link** | Delivery *within one local network*; uses MAC addresses; frames. | **MAC addresses**, **switches**, Ethernet |
| 1 | **Physical** | The actual electrical/optical signals on cables/wireless. | Cables, voltages, radio waves |

A common memory trick (top to bottom): **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.

## 2.2 The layers that matter most for NetPractice

- **Layer 1 (Physical):** the cables in the diagram. If a link isn't drawn, no data flows. (In NetPractice you don't wire cables, they're given.)
- **Layer 2 (Data Link):** this is where **switches** live. A switch connects devices that are all on the *same local network*. It forwards frames using MAC addresses. **A switch does NOT have an IP address in these puzzles and does NOT do routing** — it just connects same-network devices together like a power strip for the network.
- **Layer 3 (Network):** this is where **IP addresses**, **subnet masks**, **routers**, and **gateways** live. **This is 95% of NetPractice.** Everything about "can host A reach host B" is decided here.
- **Layer 4 (Transport):** **TCP** vs **UDP**. TCP is reliable and ordered (used for web pages, files); UDP is fast and connectionless (used for streaming, games). NetPractice doesn't make you configure this, but you should be able to explain it.

**TCP/IP model note:** In practice people often use the simpler **TCP/IP model** with 4 layers (Application, Transport, Internet, Link) that maps onto OSI. When the project says "TCP/IP addressing," it's talking about Layer 3/IP concepts.

---

# PART 3 — IP addresses in depth (IPv4)

This is the heart of everything. Slow down here.

## 3.1 What an IPv4 address looks like

An IPv4 address is **32 bits** long. We write it as four numbers separated by dots, called **octets** (each octet = 8 bits):

```
192.168.1.10
```

Each octet is a number from **0 to 255** (because 8 bits can represent 2^8 = 256 different values, i.e. 0 through 255).

So a valid IPv4 address has four octets, each between 0 and 255. `192.168.1.10` is valid. `192.168.1.300` is **invalid** (300 > 255). `256.0.0.1` is invalid.

## 3.2 Binary — you must understand this

Computers store IP addresses in **binary** (only 0s and 1s). To solve NetPractice by hand you need to convert between decimal and binary for a single octet (0–255). It's easier than it looks because each octet is always exactly 8 bits.

Each of the 8 bit positions in an octet has a fixed value (a power of 2):

| Bit position | 1st | 2nd | 3rd | 4th | 5th | 6th | 7th | 8th |
|--------------|-----|-----|-----|-----|-----|-----|-----|-----|
| Value | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

The leftmost bit is worth **128**, the rightmost is worth **1**. **Memorize this row: 128 64 32 16 8 4 2 1.** (Each number is half the one before it.)

### Decimal → binary (for one octet)

To convert a decimal number (0–255) to 8 bits, go left to right. Ask: "does 128 fit into my number?" If yes, write `1` and subtract it; if no, write `0`. Move to 64, then 32, etc.

**Example: convert 200 to binary.**
- 128 fits into 200? Yes → bit `1`, remainder 200 − 128 = 72
- 64 fits into 72? Yes → bit `1`, remainder 72 − 64 = 8
- 32 fits into 8? No → bit `0`
- 16 fits into 8? No → bit `0`
- 8 fits into 8? Yes → bit `1`, remainder 0
- 4 fits into 0? No → `0`
- 2? No → `0`
- 1? No → `0`

Result: `11001000` = 200. ✓ (Check: 128 + 64 + 8 = 200.)

### Binary → decimal (for one octet)

Add up the position values wherever there's a `1`.

**Example: `10101100` = ?**
- 128(1) + 64(0) + 32(1) + 16(0) + 8(1) + 4(1) + 2(0) + 1(0)
- = 128 + 32 + 8 + 4 = **172**

### The full 32-bit address

`192.168.1.10` in binary is just four octets side by side:

```
192      168      1        10
11000000 10101000 00000001 00001010
```

You rarely need all 32 bits at once — you work one octet at a time.

---

# PART 4 — The subnet mask (the single most important concept)

If you understand the subnet mask deeply, NetPractice becomes easy. If you don't, it's impossible. Spend real time here.

## 4.1 The core idea: an IP address has two parts

Every IP address is secretly split into two parts:

1. **Network portion** — identifies *which network* the address belongs to. (Like the city + street of a mailing address.)
2. **Host portion** — identifies *which specific device* within that network. (Like the house number.)

The problem: looking at `192.168.1.10` alone, you **cannot tell** where the network part ends and the host part begins. That's exactly what the **subnet mask** tells you.

## 4.2 What the mask is

The subnet mask is also 32 bits, written like an IP address (e.g. `255.255.255.0`). Its rule:

- Every bit that is **1** in the mask marks a **network** bit.
- Every bit that is **0** in the mask marks a **host** bit.
- **The 1s always come first (all on the left), then the 0s** — they're never mixed. A mask like `255.0.255.0` is invalid.

Look at `255.255.255.0` in binary:

```
255      255      255      0
11111111 11111111 11111111 00000000
```

That's **24 ones followed by 8 zeros**. So: the first 24 bits (first three octets) are the network; the last 8 bits (last octet) are the host.

## 4.3 CIDR notation (the /number shortcut)

Because masks are always "some 1s then some 0s," we can just count the 1s. That count is called the **prefix length** and is written after a slash:

- `255.255.255.0` = 24 ones = **/24**
- `255.255.0.0` = 16 ones = **/16**
- `255.0.0.0` = 8 ones = **/8**
- `255.255.255.128` = 25 ones = **/25**
- `255.255.255.192` = 26 ones = **/26**

So `192.168.1.10/24` means the address `192.168.1.10` with a 24-bit network portion.

## 4.4 The complete mask conversion table (MEMORIZE THE RIGHT COLUMN)

Because the 1s are contiguous, each octet of a mask can only be one of these 9 values. This table is your most important tool. The right column is the number of 1-bits in that octet.

| Mask octet (decimal) | Binary | Number of 1s |
|----------------------|-----------|--------------|
| **0** | `00000000` | 0 |
| **128** | `10000000` | 1 |
| **192** | `11000000` | 2 |
| **224** | `11100000` | 3 |
| **240** | `11110000` | 4 |
| **248** | `11111000` | 5 |
| **252** | `11111100` | 6 |
| **254** | `11111110` | 7 |
| **255** | `11111111` | 8 |

Notice the decimal values are cumulative sums from the left: 128, 128+64=192, 192+32=224, 224+16=240, and so on. **Any mask octet must be one of these 9 numbers.** If a NetPractice mask octet is, say, `100` or `200` or `7`, it's invalid.

### Converting a full mask to CIDR

Add up the 1s per octet.
- `255.255.255.0` → 8 + 8 + 8 + 0 = **/24**
- `255.255.255.192` → 8 + 8 + 8 + 2 = **/26**
- `255.255.240.0` → 8 + 8 + 4 + 0 = **/20**

### Converting CIDR to a full mask

Fill 1s from the left, in groups of 8.
- **/26** → 26 ones = full octets `255.255.255` (24 ones) + 2 more ones in the 4th octet = `192` → `255.255.255.192`
- **/20** → `255.255` (16) + 4 more ones = `240` → `255.255.240.0`
- **/9** → `255` (8) + 1 more one = `128` → `255.128.0.0`

---

# PART 5 — The network address, broadcast address, and usable host range

Now we use the mask to answer the real question. Given an IP and a mask, we can compute three things for its network:

1. **Network address** — the "name" of the network (the first address in the block). Host bits all set to **0**.
2. **Broadcast address** — the last address in the block, used to reach everyone at once. Host bits all set to **1**.
3. **Usable host addresses** — everything *between* those two. These are the addresses you can actually assign to devices.

**Critical rule:** The network address and the broadcast address can **never** be assigned to a device. They are reserved.

## 5.1 How to find the network address (the "AND" operation)

The network address = **IP AND mask**, bit by bit. The AND rule: `1 AND 1 = 1`; everything else = `0`. In practice, with the mask, this means:

- Where the mask octet is **255**, keep the IP octet unchanged.
- Where the mask octet is **0**, the result octet becomes **0**.
- Where the mask octet is *partial* (128/192/.../254), you must do the math on that one octet (shown below).

### Easy example (mask ends in 0 or 255)

IP `192.168.1.10`, mask `255.255.255.0` (/24):
- 255 → keep 192
- 255 → keep 168
- 255 → keep 1
- 0 → becomes 0

**Network address = `192.168.1.0`.**
Broadcast = same network but host bits all 1 = **`192.168.1.255`**.
Usable range = **`192.168.1.1` to `192.168.1.254`**.

So any two devices with masks `/24` are on the same network **if and only if their first three octets match**. `192.168.1.10` and `192.168.1.200` → same network (both `192.168.1.x`). `192.168.1.10` and `192.168.2.10` → different networks.

## 5.2 The harder case: a partial (non-255, non-0) mask octet

When the mask octet is something like 192, 224, 240, etc., the network is divided into equal-size **blocks**, and you need to find which block your IP falls into. Use the **"block size" trick** — no full binary needed.

**Block size = 256 − (the mask octet value).**

The networks in that octet start at 0 and step up by the block size.

### Worked example

IP `192.168.1.70`, mask `255.255.255.192` (/26).

- The interesting octet is the 4th (mask octet = 192).
- Block size = 256 − 192 = **64**.
- So networks in the 4th octet start at: 0, 64, 128, 192.
- Which block is 70 in? 70 falls between 64 and 128, so the block starts at **64**.

Therefore:
- **Network address = `192.168.1.64`**
- Next network starts at 128, so **broadcast = `192.168.1.127`** (one below the next block start).
- **Usable range = `192.168.1.65` to `192.168.1.126`.**

### Another worked example (partial in the 3rd octet)

IP `10.5.130.40`, mask `255.255.192.0` (/18).

- Interesting octet is the 3rd (mask octet = 192).
- Block size = 256 − 192 = 64. Blocks: 0, 64, 128, 192.
- 130 falls between 128 and 192 → block starts at **128**.
- Network address = `10.5.128.0`.
- Broadcast: the block covers 3rd octet 128–191, and the 4th octet (mask 0) spans full 0–255, so broadcast = `10.5.191.255`.
- Usable range = `10.5.128.1` to `10.5.191.254`.

## 5.3 How many usable hosts does a network hold?

Number of addresses in the block = 2^(number of host bits).
Usable hosts = that number **minus 2** (subtract network + broadcast).

Host bits = 32 − prefix length.

| Prefix (CIDR) | Host bits | Total addresses | Usable hosts |
|---------------|-----------|-----------------|--------------|
| /24 | 8 | 256 | 254 |
| /25 | 7 | 128 | 126 |
| /26 | 6 | 64 | 62 |
| /27 | 5 | 32 | 30 |
| /28 | 4 | 16 | 14 |
| /29 | 3 | 8 | 6 |
| /30 | 2 | 4 | **2** |
| /31 | 1 | 2 | 0 (special case) |
| /32 | 0 | 1 | 1 (single host) |

**The /30 is extremely common in NetPractice** for the link between two routers: it gives exactly 2 usable addresses — perfect for a point-to-point link (one for each router interface).

Example /30: IP `.0` = network, `.1` and `.2` = the two usable hosts, `.3` = broadcast. So a `/30` block like `10.0.0.0/30` has usable addresses `10.0.0.1` and `10.0.0.2` only.

---

# PART 6 — The golden rule: when can two devices talk directly?

**Two devices can communicate directly (without a router) if and only if they are on the SAME network — meaning their IP-AND-mask gives the SAME network address, using the same mask.**

This is *the* rule you apply constantly. To check it:

1. Take device A's IP and mask → compute A's network address.
2. Take device B's IP and mask → compute B's network address.
3. If the two network addresses are **identical**, they're on the same network and can talk directly.
4. If they differ, they're on **different networks** and need a **router/gateway** to communicate.

**Two important sub-rules NetPractice checks:**

- **The masks must match.** Two devices on the same segment must use the same subnet mask. If A uses /24 and B uses /25 on the same wire, that's a misconfiguration even if the network address seems to line up.
- **Each device's IP must be a *usable host* address in that network** — not the network address, not the broadcast address, and it must fall inside the block.

### Quick same-network check example

- A: `192.168.1.10 /24` → network `192.168.1.0`
- B: `192.168.1.20 /24` → network `192.168.1.0`
- Same → they can talk directly. ✓

### Quick different-network example

- A: `192.168.1.10 /24` → network `192.168.1.0`
- B: `192.168.2.10 /24` → network `192.168.2.0`
- Different → they need a router in between. ✗ (directly)

---

# PART 7 — Switches, routers, and gateways

## 7.1 Switch (Layer 2)

A **switch** connects multiple devices that are all on the **same network**. It has no IP address in NetPractice and makes no decisions about networks — it simply lets same-network devices reach each other. Think of it as a hub/junction. In a NetPractice diagram, if hosts hang off a switch, they must all be configured to be on the **same subnet**.

## 7.2 Router (Layer 3)

A **router** connects **different networks** together and forwards packets between them. Key facts:

- A router has **multiple interfaces**, and **each interface has its own IP address and mask**, belonging to a **different network**.
- Each router interface acts as the **doorway (gateway)** into its network.
- For a router interface to belong to a given network, its IP must be a valid usable host in that network — and it must be on the same subnet as the devices it serves on that side.

Example: a router R with two interfaces:
- Interface R1: `192.168.1.254 /24` → sits on network `192.168.1.0/24`
- Interface R2: `10.0.0.1 /24` → sits on network `10.0.0.0/24`

Now hosts on `192.168.1.0/24` can reach hosts on `10.0.0.0/24` by sending through R.

## 7.3 Default gateway

When a device wants to send a packet to a destination on a **different** network, it doesn't know the whole internet. It just sends the packet to its **default gateway** — a router interface on its *own* local network that will forward the packet onward.

**The default gateway MUST be:**
1. An IP address that is **on the same network** as the device itself (same subnet — reachable directly), and
2. Usually the **router's interface IP** on that side.

If a host is `192.168.1.10/24`, its gateway must be something like `192.168.1.254` (a usable address in `192.168.1.0/24`, typically the router's near-side interface). A gateway of `10.0.0.1` would be **wrong** because the host can't even reach it directly (different network).

This is one of the most common NetPractice fixes: **set the host's gateway to the router interface IP that's on the host's own subnet.**

---

# PART 8 — Routing tables and routes (the "Routes" boxes in NetPractice)

In NetPractice, hosts and routers have a **Routes** table with two columns:

```
Destination        Gateway (Next hop)
0.0.0.0/0     =>   <some IP>
```

## 8.1 What a route means

A route says: "To reach **this destination network**, send the packet to **this next-hop gateway**." The router/host looks up the destination of each packet in its table and forwards accordingly.

## 8.2 The default route: `0.0.0.0/0`


`0.0.0.0/0` is a special destination meaning **"any destination / everything else."** A route with destination `0.0.0.0/0` is the **default route** — the catch-all. It says: "For anything I don't have a more specific route for, send it here."

For a simple host, its routing table is usually just:
```
0.0.0.0/0   =>   <default gateway IP>
```
Meaning "send everything not on my local network to my gateway."

## 8.3 The next-hop must be directly reachable

**A route's gateway (next hop) must be an address the device can reach directly — i.e., on one of the device's own connected networks.** You cannot point a route at an IP you can't physically reach in one hop. This is the second most common NetPractice error: a route's gateway is set to an address on the wrong subnet.

## 8.4 Routers need routes in BOTH directions

For A to talk to B *and get a reply*, routing must work both ways:
- The routers between them need a route toward B's network (forward path), **and**
- a route toward A's network (return path).

In multi-router levels, you often must fill in a route on router R2 pointing back toward R1's side, and vice versa. If only one direction is configured, the packet arrives but the reply can't return, and the level stays "KO."


## 8.5 Reading the logs

At the bottom of the NetPractice page, logs trace each attempt:
- `on X: packet accepted` — good, it left/entered X fine.
- `destination does not match any interface` — the destination isn't local to X, so X consults its routing table.
- `pass through routing table` — X is now looking for a route.
- `destination does not match any route` (in red) — **X has no route for this destination → you need to add/fix a route or gateway on X.**
- `wrong host` / `Correct IP reached but wrong host` — the packet got to a machine, but not the intended one; usually an IP is set to the wrong value.

**Use the logs to find *which device* is failing and *why*.** They tell you exactly where the path breaks.

---

# PART 9 — Special and reserved addresses to recognize


- **`0.0.0.0`** — "this/any." As a route destination with /0 it means "everything." Not assignable to a host as its own IP.
- **`127.0.0.1`** (and all of `127.0.0.0/8`) — **loopback**, refers to the device itself. Never used on the wire.
- **Network address** (host bits all 0) — reserved, not assignable.
- **Broadcast address** (host bits all 1) — reserved, not assignable.
- **Private ranges** (used in internal networks, common in NetPractice):
  - `10.0.0.0` – `10.255.255.255` (10.0.0.0/8)
  - `172.16.0.0` – `172.31.255.255` (172.16.0.0/12)
  - `192.168.0.0` – `192.168.255.255` (192.168.0.0/16)
- **Octet limit:** every octet 0–255. Anything higher is invalid.

NetPractice will reject an interface whose IP equals its own network or broadcast address, or that's out of range.

---

# PART 10 — The step-by-step method to solve ANY level

Follow this every time. It works from the simplest level to the hardest.

### Step 1 — Read the goal(s)
At the top it says something like "host A needs to communicate with host B." Note the source and destination. There may be more than one goal.

### Step 2 — Map the topology
List every device and every interface. For each, write down its **IP**, **mask**, **gateway/routes**, and note which are **editable** (white) vs **fixed** (shaded). You can only change the editable ones — everything must be made consistent with the fixed ones.

### Step 3 — Group devices into networks (segments)
A "segment" is everything connected without crossing a router — i.e., devices joined directly or through a switch. Every device on the same segment must:
- share the **same subnet mask**, and
- have IPs that all compute to the **same network address**, and
- each IP must be a **usable host** (not network/broadcast, in range), and
- all IPs must be **distinct** (no duplicates).

### Step 4 — Fix each segment's addressing
For each segment, pick the mask (usually dictated by a fixed field) and make sure every device's IP lands in the same network block and is usable. Compute the network/broadcast/range using the block-size trick from Part 5 to verify.

### Step 5 — Set every host's default gateway
Each host's gateway must be the **router interface IP on that host's own segment** (same subnet, directly reachable). If the host's routes table shows `0.0.0.0/0 => ____`, put the near-side router interface IP there.

### Step 6 — Configure router interfaces
Each router interface must have an IP that is a valid usable host **on the segment it faces**, sharing that segment's mask. Two interfaces of the same router are on two different networks — make sure you're putting the right one on each side.

### Step 7 — Configure routes between routers (multi-router levels)
On each router, add/fix a route so it knows how to reach the *far* networks:
- Destination = the far network (or `0.0.0.0/0` as a catch-all if it only has one way out).
- Gateway/next-hop = the neighboring router's interface IP **on the shared link** (must be directly reachable).
- Do this in **both directions** so replies can return.

### Step 8 — Check again
Click **[Check again]**. Read the logs. Find the first red line, identify the device that failed and why (no route? wrong IP? bad gateway?), fix that one thing, and re-check. Repeat until all goals are OK.

### Step 9 — Export
Click **[Get my config]** and save the file. Move to the next level.

---

# PART 11 — Fully worked mini-examples

## Example A — Two hosts + a switch (single network)

Goal: Host A ↔ Host B. Both hang off one switch (same segment).
- A: `192.168.1.10 /24` (fixed)
- B: IP editable, mask `255.255.255.0`

They must share network `192.168.1.0/24`. So B must be `192.168.1.X` where X is 1–254, not 10 (A already uses it), not 0, not 255. **Set B = `192.168.1.20`.** Done — same network, direct communication, no gateway needed.

## Example B — Two hosts across one router

- Segment 1: Host A + router interface R1
- Segment 2: Host B + router interface R2

Given:
- A: `192.168.1.10 /24`, gateway = ____
- R1: `192.168.1.254 /24` (faces segment 1)
- R2: `10.0.0.1 /24` (faces segment 2)
- B: `10.0.0.10 /24`, gateway = ____

Fix:
- A's gateway = **`192.168.1.254`** (R1, same subnet as A). ✓
- B's gateway = **`10.0.0.1`** (R2, same subnet as B). ✓

Now A→B: A sees B is on a different network, sends to gateway R1, router forwards out R2 to B. Reply works because B's gateway (R2) can route back to `192.168.1.0/24` since R1 is directly connected. ✓

## Example C — Choosing a /30 for a router-to-router link

Two routers linked directly. You want the smallest network with 2 usable hosts → **/30**.

Pick block `10.10.10.0/30`:
- Network = `10.10.10.0`
- Usable = `10.10.10.1`, `10.10.10.2`
- Broadcast = `10.10.10.3`

Set R1's link interface = `10.10.10.1/30`, R2's link interface = `10.10.10.2/30`. Both masks `255.255.255.252`. They're now directly connected on the same tiny network.

## Example D — Partial mask trap

A host is fixed at `172.16.5.130 /26` and you must give the router interface on that segment a valid IP.

- Mask /26 → 4th octet mask = 192 → block size 64 → blocks 0, 64, 128, 192.
- 130 is in the **128–191** block. Network = `172.16.5.128`, broadcast = `172.16.5.191`, usable `172.16.5.129`–`172.16.5.190`.
- So the router interface must be in `172.16.5.129`–`172.16.5.190`, ≠ 130. E.g. **`172.16.5.129`**. A value like `172.16.5.200` would be **wrong** (different block).

---

# PART 12 — The mistakes that cause 90% of failed checks

1. **Gateway on the wrong subnet** — the host's gateway isn't reachable because it's not on the host's own network. Fix: gateway = near-side router interface IP.
2. **Mismatched masks on the same segment** — one device /24, another /25. Fix: make masks identical per segment.
3. **IP is actually the network or broadcast address** — e.g. assigning `.0` or `.255` on a /24. Fix: choose a usable host address.
4. **IP in the wrong block with a partial mask** — the classic /26, /27 trap. Fix: use the block-size trick to land in the right block.
5. **Missing or wrong route on a router** — logs say "does not match any route." Fix: add a route (correct destination + directly-reachable next hop).
6. **Return path forgotten** — only one direction configured. Fix: routes in both directions.
7. **Octet out of range / invalid mask octet** — e.g. mask octet like 100 or 255.0.255.0. Fix: use only 0/128/192/224/240/248/252/254/255, 1s-first.
8. **Duplicate IPs on the same network** — two devices share the same address. Fix: make them distinct.

---

# PART 13 — Quick reference cheat sheet (defense-day survival)

**Mask octet values (only legal ones):** 0, 128, 192, 224, 240, 248, 252, 254, 255
**Bit position values:** 128, 64, 32, 16, 8, 4, 2, 1

**Block size = 256 − mask octet.** Networks step by that size in the interesting octet.

**Network address** = host bits set to 0 (first address of block).
**Broadcast** = host bits set to 1 (last address of block).
**Usable range** = network+1 … broadcast−1.
**Usable hosts** = 2^(host bits) − 2.

**Same network test:** (IP_A AND mask) == (IP_B AND mask), with equal masks → can talk directly.

**Default gateway rule:** must be on the device's own subnet and be the router interface facing that subnet.

**Route rule:** next-hop must be directly reachable; `0.0.0.0/0` = default/catch-all; configure both directions.

**Common prefixes:** /24=256(254 usable), /25=128(126), /26=64(62), /27=32(30), /28=16(14), /29=8(6), /30=4(2).

**Logs:** find the first red line → that device lacks a route or has a bad IP/gateway → fix it → re-check.

---

# PART 14 — What to read to reinforce this (Resources)

Understanding, not memorizing, is what the defense tests. Good sources on the exact concepts NetPractice uses:

- **TCP/IP addressing & subnetting** — any "IP subnetting for beginners" tutorial; practice converting masks ↔ CIDR and finding network/broadcast addresses by hand.
- **Subnet mask & CIDR** — read about how the mask splits network vs host bits and why /24, /26, /30 give the host counts they do.
- **Default gateway & routing tables** — how a host decides "local delivery vs send to gateway," and how routers forward using their tables.
- **Routers vs switches** — Layer 3 vs Layer 2; why a switch connects one network and a router joins many.
- **OSI model** — the 7 layers, focusing on Layer 2 (Data Link / switches / MAC) and Layer 3 (Network / IP / routers).
- **Practice tool:** a subnet calculator to *check* your by-hand answers while learning (but do the math yourself — no tools allowed at defense).

---

# PART 15 — README.md requirements for submission

Your repository must contain a `README.md` (in **English**) with at least:

1. **First line, italicized, exactly:** *This project has been created as part of the 42 curriculum by <login1>[, <login2>[, <login3>[...]]].*
2. **Description** section — what the project is, its goal, brief overview.
3. **Instructions** section — how to run the interface (`run.sh`, or `python3 -m http.server 49242` then `http://localhost:49242`), how to export configs with **Get my config**, and submission requirements.
4. **Resources** section — list the networking concepts studied (TCP/IP addressing, subnet masks, default gateways, routers and switches, OSI layers), classic references, **and a description of how AI was used** (which tasks, which parts).
5. **Submission details** — state that **10 exported config files (one per level)** must be placed **at the repository root**.

**Submission recap:** enter your **login** in the interface, solve all **10 levels**, export one config file per level, place all 10 at the repo root, commit and push. At defense you'll redo **3 random levels** by hand within a time limit, no external tools (a basic calculator like `bc` is the only exception).

---

## Final advice

Do the levels **in order** — they get progressively harder and each teaches one new idea (single network → gateway → one router → multiple routers → tricky masks). If you can do every worked example in Part 11 by hand without looking, and you can recite the cheat sheet in Part 13, you're ready for the defense. Good luck.
