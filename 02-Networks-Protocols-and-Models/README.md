# Module 02: Networks, Protocols, and Models

**Status:** Completed  
**Latest checkpoint:** Cisco sections 2.0–2.8 completed  
**Module exam:** Passed — 100%  
**Overall module progress:** 100%

## Module objective

Explain how network protocols enable devices to access local and remote network resources.

## Official topic sequence and current status

| Cisco section | Topic | Status |
|---|---|---|
| 2.0 | Introduction | **Completed — 3/3** |
| 2.1 | Device Communication Rules | **Completed — 5/5** |
| 2.2 | Protocols | **Completed — 3/3** |
| 2.3 | Protocol Suites | **Completed — 6/6** |
| 2.4 | Standards Organizations | **Completed — 4/4; activity 8/8** |
| 2.5 | Reference Models | **Completed — 4/4; Build the Stack activity complete** |
| 2.6 | Data Encapsulation | **Completed — 4/4; Traveling Letter 7/7; Packet Tracer completed** |
| 2.7 | IP and Ethernet Primer | **Completed — 9/9; Delivery Address Pair 4/4** |
| 2.8 | Summary | **Completed — 2/2** |

## Original notes

### 2.0 — Introduction

The module focuses on how network protocols allow devices to access local and remote network resources. Its sequence moves from communication rules and protocols to protocol suites, standards organizations, reference models, encapsulation, and the IP/Ethernet foundations.

### 2.1 — Device Communication Rules

Communication requires shared rules. Human communication can use context, gestures, and facial expressions, but network devices rely on explicit and compatible protocol rules.

Seven rule categories reviewed:

1. **Addressing:** Identifies the source and intended destination.
2. **Encoding:** Represents information in a form that devices can transmit and interpret.
3. **Formatting:** Defines the structure and order of information.
4. **Size:** Limits how much data is carried in a transmitted unit.
5. **Timing:** Controls when and how quickly data is sent and how long responses are awaited.
6. **Delivery:** Determines whether information is sent to one device, a group, or all devices.
7. **Error handling:** Defines how missing, damaged, or unsuccessfully delivered information is handled.

Not every protocol defines all seven rule categories. Different protocols provide different functions and work together.

**Activity evidence:** Completed Cisco's “The Breakdown” activity, restoring seven independent communication exchanges by identifying missing protocol rules and verifying recovery.

**Reinforcement:** Correctly identified encoding as the rule category involved when devices interpret a message differently; addressing as the category that identifies source and destination; and standardization as the basis for interoperability across manufacturers.

### 2.2 — Protocols

A network request requires several protocols, each contributing a particular function. No single protocol performs every communication task.

Protocol roles reviewed in the Cisco activity:

- **Local network communication:** Ethernet and Wi-Fi.
- **Network and application services:** DHCP, DNS, and HTTP.
- **Addressing and forwarding:** IP.
- **Application delivery / transport:** TCP and UDP.
- **Secure communication:** TLS.
- **Reliability:** Protocol mechanisms can detect missing data and use acknowledgments or retransmissions where applicable.
- **Sequencing:** Helps place received data in the correct order.
- **Route exchange:** OSPF and BGP allow routers to exchange information about paths to destination networks.

**Activity evidence:** “Build the Protocol Team” completed; Cisco course outline showed section 2.2 at 3/3.

### 2.3 — Protocol Suites

A protocol suite is a group of complementary protocols that work together to support communication. The TCP/IP protocol suite provides the framework used for communication across local networks and interconnected networks.

Key distinction reinforced:

- **Ethernet and Wi-Fi** provide local network communication over wired or wireless LAN technologies.
- **IP** provides logical addressing and forwarding between networks.
- Protocols work together; they do not replace one another simply because they operate at different parts of the communication path.

Historical and development topics covered in the section included the evolution of protocols, ARPANET and the Internet, the development of Ethernet and Wi-Fi, and the TCP/IP protocol suite.

**Activity evidence:** “Two Problems, Two Solutions” completed. The activity reinforced that local network delivery and communication across interconnected networks are separate but complementary functions. Cisco course outline showed section 2.3 at 6/6.

### 2.4 — Standards Organizations

Reviewed open standards, Internet standards and Requests for Comments (RFCs), standards for network media and communications, and the roles of standards organizations.

Key ideas reinforced:

- Open standards support interoperability between products and technologies from different vendors.
- Internet-Drafts are works in progress and should not be confused with finalized standards.
- IETF standards work includes discussion, testing, review, and publication.
- Different standards organizations contribute different technical roles; no single organization defines every aspect of network communication.

**Activity evidence:** Completed “Is This a Real Standard?” with all 8 of 8 scenarios complete. Cisco course outline showed section 2.4 at 4/4.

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

### 2.6 — Data Encapsulation

Studied why data is sent in pieces and how protocol information is added during encapsulation and removed in reverse order during de-encapsulation at the receiving host.

**Key idea:** Each layer treats the complete PDU from the layer above as data, adds the protocol information required for its own function, and passes the resulting PDU down the stack. At the destination, the receiving host removes the protocol information in reverse order as data moves up the stack.

**Activity evidence:** Completed “The Traveling Letter” with all 7 of 7 checkpoints. The activity traced one piece of application data as protocol information was added for transmission and removed at the receiving host.

**Packet Tracer practical:** Completed “Investigate the TCP/IP and OSI Models in Action.” Packet Tracer displayed “Congratulations Guest! You completed the activity.” This is recorded as completed practical evidence for section 2.6.

### 2.7 — IP and Ethernet Primer

Completed Cisco section 2.7 (9/9). The “Build the Delivery Address Pair” activity was completed with all 4 of 4 scenarios.

**Key idea:** The destination IPv4 address identifies the final destination host. The destination MAC address identifies the interface that should receive the Ethernet frame on the sender's current local network. If the final destination is on another network, the sender forwards the frame to its default gateway; the destination IP remains that of the remote host while the destination MAC is the gateway's local interface address.

### 2.8 — Summary and Module Exam

Completed Cisco section 2.8 (2/2). The separate 20-question Module 2 exam was passed with **100%**. The Cisco course outline showed Module 2 at 100%.

## Practical work

- Cisco NetAcad sections 2.0–2.8 completed.
- The Module 2 exam was passed with 100%.
- The 2.1 “The Breakdown” activity was completed (seven communication breakdowns).
- The 2.2 “Build the Protocol Team” activity was completed.
- The 2.3 “Two Problems, Two Solutions” activity was completed.
- The 2.4 “Is This a Real Standard?” activity was completed (8/8 scenarios).
- The 2.5 “Build the Stack” activity was completed, mapping the four TCP/IP layers to the seven OSI layers.
- **Packet Tracer:** Completed the section 2.6 activity “Investigate the TCP/IP and OSI Models in Action”; Packet Tracer displayed its completion confirmation.
- **Wireshark:** Reviewed a capture with the display filter `icmp`. The packet list showed ICMP Echo Requests and Echo Replies between `192.168.1.26` and `192.168.1.56`: eight displayed packets, representing four request/reply exchanges. The selected packet was 74 bytes and its protocol details showed **Ethernet II → IPv4 → ICMP**. Wireshark reported 0 dropped packets.
- **Evidence:** Cisco and Wireshark screenshots were reviewed in the study conversation. They have not been uploaded to this repository; no screenshot or PCAP file is claimed as a committed artifact.

## Verification and troubleshooting

The user's reinforcement responses for section 2.1 correctly identified:
- Encoding when two devices cannot interpret a message consistently.
- Addressing when information must reach a specific destination.
- Standardization as the basis for interoperability among devices from different manufacturers.

The Wireshark capture provides a practical observation of ICMP request/reply traffic and the Ethernet, IPv4, and ICMP protocol layers. The display filter `icmp` isolates ICMP packets for inspection. The capture shows successful request/reply exchanges between the two listed IPv4 addresses; it does not by itself establish the full route taken between the hosts.

Course completion, quiz performance, practical activity completion, and conceptual understanding are recorded separately. Module 2's 20-question exam was passed with 100%.

## Knowledge check and reflection

- **Course sections completed:** 2.0–2.8.
- **Cisco section scores/progress shown:** 2.0 (3/3), 2.1 (5/5), 2.2 (3/3), 2.3 (6/6), 2.4 (4/4), 2.5 (4/4), 2.6 (4/4), 2.7 (9/9), and 2.8 (2/2).
- **Conceptual verification:** Reinforcement assessment on OSI/TCP/IP layered models, encapsulation, de-encapsulation, and PDU names was passed in the study conversation.
- **Next action:** Proceed to Module 3 — The Physical Layer, beginning with the official Cisco introduction.
- Module 2 is complete; do not mark later modules complete until their sections and assessments are confirmed.
