# Module 01: Introducing the Network

**Status:** In progress  
**Cisco topics studied:** 1.1–1.6, 1.8, and 1.9; Topic 1.7 status requires confirmation  
**Next:** Verify Topic 1.7 status and complete the separate Module Exam

## Learning objectives

Module objective: Explain the advances in modern network technologies.

Topics studied so far:

- **1.1 The Connected Network World:** Everyday connected activities; why network technologies evolve; trusted sources, evidence checking, and responsible AI use.
- **1.2 Network Components:** Clients and servers; peer-to-peer networks; end devices/hosts; intermediary devices; copper, fiber, and wireless media.
- **1.3 Networks From LANs to the Internet:** Networks of different sizes; home, SOHO, enterprise and Internet; LANs and interconnected organizational LANs; network boundaries and ISP interconnection.
- **1.4 Internet Connections:** Internet access technologies covered include DSL, cable, fixed wireless, LEO satellite, cellular, and fiber.
- **1.5 Reliable Networks:** Fault tolerance, scalability, quality of service (QoS), and security.
- **1.6 Networks for Today and Tomorrow:** Network dependencies of streaming, real-time collaboration, cloud services, managed work devices, AI/data-intensive applications, IoT/OT, cybersecurity/Zero Trust, and wireless-first networking.

## Original notes

### 1.1 — The Connected Network World

Daily activities such as messaging, checking weather, and streaming music depend on network connectivity. Network technologies evolve as requirements and usage change. A networking professional should evaluate information by checking the source, publication date, supporting evidence, and reliability. AI can assist learning and troubleshooting, but its output must be independently verified.

### 1.2 — Network Components

- **End devices (hosts):** Devices that originate or receive network communication, such as laptops, servers, printers, and smartphones.
- **Intermediary devices:** Devices such as switches, routers, wireless access points, and firewalls that connect networks and forward, control, or protect traffic.
- **Client/server:** A client requests a service or resource; a server provides it. These are communication roles, not fixed hardware categories.
- **Peer-to-peer (P2P):** Devices can act as both clients and servers. P2P avoids requiring a dedicated central server, but centralized management, security, backup, and availability can be more difficult. A peer going offline generally makes its shared resources unavailable; it does not necessarily break the entire network.
- **Network media:** Copper carries electrical signals, fiber carries light, and wireless uses radio waves.

### 1.3 — Networks From LANs to the Internet

Networks exist at different scales, including home, small office/home office (SOHO), enterprise, and the Internet. A LAN connects devices in a limited area.

**Important terminology clarification:** Cisco's material shows that LAN can describe one local network or an organization's overall interconnected local network. At a detailed level, an organization may have several individual LANs (for example, departmental LANs); collectively, these can be described as the organization's local network. Be clear about which level is being discussed. Do not assume every department or building automatically equals a separate LAN; the actual design matters.

Routers or Layer 3 devices can interconnect different IP networks. An ISP provides connectivity from a customer network to the wider Internet. The Internet is a global interconnection of independently operated networks, not one enormous LAN.

### 1.4 — Internet Connections

| Access technology | Medium / method | Key point |
|---|---|---|
| DSL | Copper telephone lines | Distance from provider equipment can affect speed |
| Cable | Coaxial cable distribution network | Can share existing television infrastructure |
| Fixed wireless | Radio link to a fixed receiver | Useful where wired infrastructure is limited |
| LEO satellite | Low Earth orbit satellite link | Useful in remote locations |
| Cellular | Mobile radio network | Coverage, signal and congestion affect performance |
| Fiber | Optical fiber carrying light | High bandwidth and suitable for large data transfers |

Internal LAN connectivity and Internet access technology are different parts of a network. A company can use Ethernet and Wi-Fi internally while using a fiber, cable, or wireless service to reach its ISP.

### 1.5 — Reliable Networks

Cisco identifies four basic requirements of a reliable network:

1. **Fault tolerance:** The network continues to operate when a component or connection fails. Redundancy and alternate paths can help maintain service.
2. **Scalability:** The network can accommodate growth in users, devices, applications, and traffic without requiring a complete redesign.
3. **Quality of Service (QoS):** Network traffic can be managed and prioritized so that time-sensitive or important applications receive suitable treatment when resources are constrained. For example, voice traffic may need priority over large background file transfers.
4. **Security:** Network infrastructure, devices, services, and data are protected from unauthorized access, misuse, and threats. Public services should be reachable by intended users without exposing protected internal systems.

**Scenario activity:** Completed Cisco's eight-scenario “What Does This Network Need?” activity with 8/8 correct.

### 1.6 — Networks for Today and Tomorrow

Modern applications and organizational workflows depend on network infrastructure, even when the user interface makes a service appear self-contained.

Areas covered in Cisco's topic:

- **Network as essential infrastructure:** Connectivity underpins access to services, communication, and data exchange.
- **Video on demand and live streaming:** Depend on sufficient bandwidth and stable connectivity; live services are particularly sensitive to delay and disruption.
- **Real-time communications and collaboration:** Voice/video meetings require timely packet delivery, low latency, and minimal packet loss or jitter.
- **Cloud services:** Applications, storage, and processing hosted remotely depend on network reachability and service availability.
- **Managed work devices:** Organizations use centralized management, identity, configuration, and security policies to administer endpoint devices.
- **AI and data-intensive applications:** May depend on access to remote compute, large datasets, cloud platforms, and high-capacity data movement. Not every AI task is cloud-based; some processing can occur locally.
- **IoT and operational technology (OT):** Connected sensors, devices, and control systems exchange operational data; availability, security, and sometimes real-time behavior are important.
- **Cybersecurity and Zero Trust:** Access decisions should be based on verified identity, device context, policy, and least privilege rather than automatically trusting a user or device because it is inside a network.
- **Wireless-first networking:** Wireless access is a primary connectivity method for many users and devices, while still depending on access points, switching, routing, and upstream network services.

**Activity result:** Completed Cisco's 1.6.10 “What Happens When the Network Changes?” activity, with 6 of 6 scenarios completed. The scenarios reinforced how loss of connectivity affects cloud-dependent services, how inconsistent connections affect real-time collaboration, how local processing can continue when a remote connection disappears, how device identity and access policy differ, how disconnected physical devices lose data exchange, and how traffic leaving an access point depends on the wider network infrastructure.

### 1.7 — Network Security (in progress)

Cisco's Topic 1.7 subsections reviewed so far:

- **1.7.1 End-Device Threats, Impacts, and Protection**
- **1.7.2 Protecting the Network Edge and Internal Network**
- **1.7.3 Where's Your Network Edge?**
- **1.7.4 Malicious and Accidental Security Breaches**
- **1.7.5 Make the Security Call:** Completed the six-scenario activity (6/6). The activity required identifying the protection focus (network edge or internal network), distinguishing malicious from accidental incidents, and selecting the best-fit protection for a risk.

**Security principle reinforced:** No single security measure can stop every threat. Effective protection combines technology, security policies, and informed users in layers (defense in depth).

**Progress qualification:** The Cisco course outline showed Topic 1.7 at 4/5 when the screenshots were captured. Although the 1.7.5 activity itself showed 6/6 scenarios complete, the overall Topic 1.7 section was not yet marked complete. Do not count Topic 1.7 as finished until Cisco marks the full section complete.

### 1.8 — The IT Professional

**Cisco course status:** Completed (4/4). This section covers professional roles and opportunities in the networking field. Detailed notes from the subsection have not yet been captured.

### 1.9 — Summary

**Cisco course status:** Completed (5/5), including the Module Quiz. The separate **Module Exam — Introducing the Network** appears as its own course-outline item and must be verified independently.

## Practical work

- Cisco NetAcad activities for topics 1.1–1.6 were completed.
- The Topic 1.3 “Build a Network of Networks” topology activity was completed successfully.
- The Topic 1.4 Internet access technology matching activity was completed successfully.
- The Topic 1.5 reliable-network requirements activity was completed with **8/8 correct**.
- The Topic 1.6 course section was completed (**10/10**); final dependency activity completed (**6/6 scenarios**).
- **Packet Tracer:** No Packet Tracer lab has been recorded for this module yet.
- **Evidence:** Cisco activity screenshots were reviewed in the study conversation. They have not yet been uploaded to this repository.

## Verification and troubleshooting

Guided understanding checks and Cisco activities were completed for topics 1.1–1.6. Topic 1.7.5's security activity was completed with 6/6, but the full Topic 1.7 completion status still needs confirmation. Cisco shows Topic 1.8 (4/4) and Topic 1.9 (5/5, including the Module Quiz) completed. The separate Module Exam has not yet been confirmed.

Key corrections reinforced:
- Client/server describes the role in a particular communication; end device describes a device category.
- A router is generally needed when traffic must cross IP network boundaries; same-subnet local delivery may remain within the Layer 2 switching domain.
- An organization may be described as having multiple individual LANs or one overall interconnected local network, depending on the level of description.
- A peer becoming unavailable does not necessarily make the whole P2P network fail.
- Bandwidth is capacity; throughput is the achieved data rate.
- Fault tolerance, scalability, QoS, and security address different network reliability needs.
- A service can depend on remote network resources even when its user interface appears local. Local processing may continue after a remote connection fails, but cloud-dependent features may not.
- Zero Trust emphasizes verification and policy-based access rather than implicit trust based only on network location.

## Knowledge check and reflection

- Demonstrated source-verification reasoning and recognized the production risk of applying unverified changes.
- Identified hosts and intermediary devices in a small-office scenario.
- Explained client/server roles in a file-server request.
- Explained why routers interconnect separate IP networks and how an ISP relates to the Internet.
- Compared DSL, cable, fixed wireless, satellite, cellular, and fiber.
- Correctly classified all eight reliable-network scenarios (8/8).
- Completed the Topic 1.6 course section (10/10) and final dependency activity (6/6).
- Completed the Topic 1.7.5 security-decision activity (6/6); the overall Topic 1.7 section remained at 4/5 in Cisco's outline at the time of capture.
- **Current assessment:** Cisco shows Topics 1.1–1.6, 1.8 (4/4), and 1.9 (5/5, including the Module Quiz) completed. Topic 1.7's full completion status is not yet confirmed from the available screenshots. The separate Module Exam remains to be verified.
- **Next:** Confirm Topic 1.7 status and complete the separate Module Exam before declaring Module 1 complete.
