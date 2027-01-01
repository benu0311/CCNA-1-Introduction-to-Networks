# CCNA 1: Introduction to Networks (v8)

A practical learning portfolio documenting my progress through **Cisco Networking Academy — CCNA 1: Introduction to Networks (v8)**.

This repository turns course concepts into evidence of understanding through original notes, network diagrams, Packet Tracer activities, device configurations, verification results, and troubleshooting documentation.

> **Learning status (1 January 2027):** Module 1 — Introducing the Network is completed; the separate 20-question exam was passed with **100%** (70% required). Module 2 — Networks, Protocols, and Models is **completed**; all Cisco sections 2.0–2.8 are complete and the separate 20-question Module 2 exam was passed with **100%**. Module 2 practical evidence includes the section 2.6 Packet Tracer activity, section 2.7 “Build the Delivery Address Pair” (4/4 scenarios), and a Wireshark ICMP capture showing four Echo Request/Reply exchanges (eight displayed packets; selected packet Ethernet II → IPv4 → ICMP). Module 3 — The Physical Layer is **in progress at 33%**: sections 3.0 (2/2), 3.1 (3/3), and 3.2 (7/7) are complete. The “Signal Scope” activity is complete. Understanding is currently Developing while latency causes receive a further knowledge check. No separate Module 3 Packet Tracer lab has been confirmed.

## Learning objectives

- Understand fundamental network concepts, architectures, protocols, and models.
- Build a strong foundation in Ethernet, switching, IP addressing, and routing.
- Configure and verify basic network devices using Cisco IOS.
- Practice network design and troubleshooting in Cisco Packet Tracer.
- Develop clear technical documentation and a repeatable troubleshooting approach.

## Course roadmap

| # | Module | Status |
|---:|---|---|
| 01 | Introducing the Network | **Completed — Module Exam 100%** |
| 02 | Networks, Protocols, and Models | **Completed — all sections; Module Exam 100%** |
| 03 | The Physical Layer | **In progress — 33%; sections 3.0–3.2 complete** |
| 04 | Number Systems | Not started |
| 05 | The Data Link Layer | Not started |
| 06 | Ethernet LANs | Not started |
| 07 | Basic Network Device Configuration | Not started |
| 08 | Address Resolution | Not started |
| 09 | IP at the Network Layer | Not started |
| 10 | IPv4 Addressing | Not started |
| 11 | IPv6 Addressing | Not started |
| 12 | Routing and Router Configuration | Not started |
| 13 | ICMP | Not started |
| 14 | Transport Layer | Not started |
| 15 | Application Layer | Not started |
| 16 | Network Security Fundamentals | Not started |
| 17 | Implement and Troubleshoot a Small Network | Not started |

*Module labels are concise portfolio headings; Cisco Networking Academy remains the source of the official curriculum and activities.*

## Current Module 2 checkpoint

**Module result:** All sections 2.0–2.8 completed. The separate 20-question Module 2 exam was passed with **100%**. The course outline showed Module 2 at 100%.

| Cisco section | Topic | Course status |
|---|---|---|
| 2.0 | Introduction | Completed (3/3) |
| 2.1 | Device Communication Rules | Completed (5/5) |
| 2.2 | Protocols | Completed (3/3) |
| 2.3 | Protocol Suites | Completed (6/6) |
| 2.4 | Standards Organizations | Completed (4/4; activity 8/8) |
| 2.5 | Reference Models | Completed (4/4; Build the Stack activity complete) |
| 2.6 | Data Encapsulation | Completed (4/4; Traveling Letter 7/7; Packet Tracer completed) |
| 2.7 | IP and Ethernet Primer | Completed (9/9; Delivery Address Pair 4/4) |
| 2.8 | Summary | Completed (2/2) |

### 2.7 — IP and Ethernet Primer

Completed Cisco section 2.7 (9/9). The “Build the Delivery Address Pair” activity was completed with all 4 of 4 scenarios. The activity reinforced the distinction between the final IPv4 destination and the local Ethernet destination: for a remote destination, the destination IP identifies the remote host, while the destination MAC identifies the local default gateway interface that should receive the frame on the sender's current LAN. For a local destination, both destination addresses identify the destination device.

### 2.8 — Summary and Module Exam

Completed Cisco section 2.8 (2/2). The separate 20-question Module 2 exam was passed with **100%**; the course outline showed Module 2 at 100%.

### Concepts reinforced so far

- **Communication rules:** Protocols define compatible rules for addressing, encoding, formatting, message size, timing, delivery, and error handling. Not every protocol defines every rule.
- **Standardization:** Devices from different manufacturers can interoperate when they implement compatible standards and protocols.
- **Protocols working together:** A single request relies on multiple protocols with different functions. Examples reviewed include Ethernet/Wi-Fi for local communication; IP for addressing and forwarding; TCP/UDP for transport; DHCP, DNS and HTTP for network/application services; and TLS for secure communication.
- **Protocol suites:** A suite groups complementary protocols. The TCP/IP suite supports end-to-end communication across local and interconnected networks. Ethernet/Wi-Fi handle local network delivery while IP supports communication across networks.

### 2.5 — Reference Models

Studied why layered models are used, the OSI reference model, and the TCP/IP protocol model. The completed “Build the Stack” activity mapped each TCP/IP layer to its corresponding OSI layer.

| TCP/IP layer | Corresponding OSI layer(s) | Main role |
|---|---|---|
| Application | 7 — Application; 6 — Presentation; 5 — Session | Provides network services to user applications; OSI separates application services, data representation, and session management. |
| Transport | 4 — Transport | End-to-end application delivery and port-based communication. |
| Internet | 3 — Network | Logical addressing and routing between networks. |
| Network Access | 2 — Data Link; 1 — Physical | Local frame delivery and transmission over the physical medium. |

**Key distinction:** TCP/IP groups communication functions into four implementation-oriented layers, while OSI separates them into seven layers to support conceptual analysis and troubleshooting.

**Activity evidence:** “Build the Stack” completed; Cisco course outline showed section 2.5 at 4/4.

### 2.4 — Standards Organizations

Reviewed open standards, Internet standards and Requests for Comments (RFCs), standards for network media and communications, and the roles of standards organizations. Open standards support interoperability; Internet-Drafts are works in progress; IETF standards work includes discussion, testing, review, and publication; and different organizations contribute different technical roles rather than one organization defining every aspect of networking.

**Activity evidence:** Completed “Is This a Real Standard?” with all 8 of 8 scenarios complete. Cisco course outline showed section 2.4 at 4/4.

## Current Module 3 checkpoint — The Physical Layer

**Status:** In progress; Cisco course outline showed 33% after completing sections 3.0–3.2.

| Cisco section | Topic | Confirmed status |
|---|---|---|
| 3.0 | Introduction | **Completed — 2/2** |
| 3.1 | Physical Layer Purpose and Operation | **Completed — 3/3** |
| 3.2 | Physical Layer Standards and Performance | **Completed — 7/7** |
| 3.3 | Copper Cabling | Not started |
| 3.4 | UTP Cabling | Not started |
| 3.5 | Fiber-Optic Cabling | Not started |
| 3.6 | Wireless Media and WLANs | Not started |
| 3.7 | Physical Layer Troubleshooting | Not started |
| 3.8 | Summary | Not started |

The completed “Signal Scope” activity reinforced the distinction between encoding and signaling, and between bandwidth, throughput, goodput, and latency. It showed a 1 Gbps link with an observed packet arrival time of 85 ms, demonstrating that high capacity does not guarantee low delay. The section 3.1 understanding check identified the Ethernet connection between a wireless access point and the switch as the first wired connection to verify when wireless clients cannot reach the wired LAN.

**Understanding status:** Developing. The comparison of 5 ms and 85 ms latency for a video call was answered correctly, but the causes of latency need one further focused check. No separate Module 3 Packet Tracer lab has yet been confirmed. Screenshots were reviewed in the study conversation but have not been uploaded as repository files.

**Next:** Continue with Cisco section **3.3 — Copper Cabling**.

## Repository structure

Each module has its own folder for original learning notes and practical evidence. Contents will grow as I complete the work.

```text
.
├── README.md
├── 01-Introducing-the-Network/
├── 02-Networks-Protocols-and-Models/
├── 03-The-Physical-Layer/
├── 04-Number-Systems/
├── 05-The-Data-Link-Layer/
├── 06-Ethernet-Switching/
├── 07-Basic-Network-Device-Configuration/
├── 08-Address-Resolution/
├── 09-The-Network-Layer/
├── 10-IPv4-Addressing/
├── 11-IPv6-Addressing/
├── 12-Routing/
├── 13-ICMP/
├── 14-The-Transport-Layer/
├── 15-The-Application-Layer/
├── 16-Network-Security-Fundamentals/
├── 17-Small-Network-Capstone/
└── Resources/
```

## How I document practical work

Where relevant, an exercise may include:

1. **Objective** — what the task demonstrates.
2. **Topology** — a diagram or Packet Tracer screenshot.
3. **Implementation** — steps and configurations I created.
4. **Verification** — commands, outputs, and observed results.
5. **Troubleshooting** — symptom, investigation, root cause, and resolution.
6. **Reflection** — what I learned and what I would improve.

## Tools

- Cisco Networking Academy — primary course and learning material.
- Cisco Packet Tracer — network simulation and practical exercises.
- Git and GitHub — version control and portfolio documentation.

## Portfolio integrity

- Notes and explanations will be my own work.
- I will not upload Cisco copyrighted course materials, answer keys, or live graded assessment answers.
- Practical results will be documented only after I have performed and verified them.
- Configurations and screenshots will be checked for credentials, private information, and sensitive network details before publication.

## Progress philosophy

I distinguish between **studied**, **understood**, **practiced**, and **independently demonstrated**. Completing a lesson or passing a knowledge check alone does not mean I have mastered the skill.

This portfolio will grow with evidence—not inflated claims.

---

**Connect:** [LinkedIn](https://www.linkedin.com/in/abenezer-ephrem-6144b3290/)
