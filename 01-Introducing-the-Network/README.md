# Module 01: Introducing the Network

**Status:** In progress  
**Cisco topics studied:** 1.1–1.5  
**Next topic:** 1.6 — Networks for Today and Tomorrow

## Learning objectives

Module objective: Explain the advances in modern network technologies.

Topics studied so far:

- **1.1 The Connected Network World:** Everyday connected activities; why network technologies evolve; trusted sources, evidence checking, and responsible AI use.
- **1.2 Network Components:** Clients and servers; peer-to-peer networks; end devices/hosts; intermediary devices; copper, fiber, and wireless media.
- **1.3 Networks From LANs to the Internet:** Networks of different sizes; home, SOHO, enterprise and Internet; LANs and interconnected organizational LANs; network boundaries and ISP interconnection.
- **1.4 Internet Connections:** Internet access technologies covered include DSL, cable, fixed wireless, LEO satellite, cellular, and fiber.
- **1.5 Reliable Networks:** Four basic requirements of reliable networks: fault tolerance, scalability, quality of service (QoS), and security.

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

**Scenario activity:** Completed Cisco's eight-scenario “What Does This Network Need?” activity with 8/8 correct. Scenarios tested identifying the primary requirement in situations involving organizational growth, service continuity during resource constraints, public access with internal protection, and voice traffic competing with large file transfers, among others.

## Practical work

- Cisco NetAcad activities for topics 1.1–1.5 were completed.
- The Topic 1.3 “Build a Network of Networks” topology activity was completed successfully.
- The Topic 1.4 Internet access technology matching activity was completed successfully.
- The Topic 1.5 reliable-network requirements activity was completed with **8/8 correct**.
- **Packet Tracer:** No Packet Tracer lab has been recorded for this module yet.
- **Evidence:** Cisco activity screenshots were reviewed in the study conversation. They have not yet been uploaded to this repository.

## Verification and troubleshooting

Guided understanding checks were completed for topics 1.1–1.4. Topic 1.5's eight-scenario activity was completed with all answers correct.

Key corrections reinforced:
- Client/server describes the role in a particular communication; end device describes a device category.
- A router is generally needed when traffic must cross IP network boundaries; same-subnet local delivery may remain within the Layer 2 switching domain.
- An organization may be described as having multiple individual LANs or one overall interconnected local network, depending on the level of description.
- A peer becoming unavailable does not necessarily make the whole P2P network fail.
- Bandwidth is capacity; throughput is the achieved data rate.
- Fault tolerance, scalability, QoS, and security address different network reliability needs; identify the primary requirement from the scenario rather than choosing based on a device or technology name.

## Knowledge check and reflection

- Demonstrated source-verification reasoning and recognized the production risk of applying unverified changes.
- Identified hosts and intermediary devices in a small-office scenario.
- Explained client/server roles in a file-server request.
- Explained why routers interconnect separate IP networks and how an ISP relates to the Internet.
- Compared DSL, cable, fixed wireless, satellite, cellular, and fiber.
- Correctly classified all eight reliable-network scenarios (8/8).
- **Current assessment:** Topics 1.1–1.5 have passed guided checks/activities. The full module is not complete.
- **Next:** Study 1.6 — Networks for Today and Tomorrow, then continue in the official Cisco sequence.
