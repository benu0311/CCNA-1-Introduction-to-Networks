# Module 03: The Physical Layer

**Status:** In progress — 33% shown in Cisco Networking Academy on 1 January 2027  
**Completed sections:** 3.0 (2/2), 3.1 (3/3), and 3.2 (7/7)  
**Understanding:** Developing — core concepts reviewed; latency causes need one more focused check.  
**Separate Packet Tracer lab:** Not yet confirmed.

## Module objective

Apply physical layer concepts to network connectivity, media selection, and common physical layer problems.

## Official topic sequence and current status

| Cisco section | Topic | Status |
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

## Learning objectives

- Explain the role of the physical layer in network connectivity and bit transmission.
- Explain physical layer standards, signaling, and performance characteristics.
- Explain the characteristics and limitations of copper cabling and common cable types.
- Explain UTP standards, termination, testing, and PoE.
- Explain fiber-optic components, types, compatibility, and uses.
- Explain wireless media properties, common wireless technologies, and enterprise WLAN operation.
- Troubleshoot common physical layer connectivity issues using available evidence.

## Original notes

### 3.1 — Physical Layer Purpose and Operation

The physical layer is responsible for representing and transmitting bits across the physical medium. It defines how devices use electrical, optical, or radio signals to carry binary information. The physical layer does not decide the meaning of the data; it carries the bit stream so that the receiving device can recover it.

**Check-your-understanding evidence:** Cisco section 3.1 completed (3/3). Correctly identified that if wireless clients can associate with an access point but cannot reach the wired network, the technician should first verify the Ethernet connection between the wireless access point and the switch. Also correctly identified that a fiber-optic link carries optical signals and the receiver recovers the bits from those signals.

### 3.2 — Physical Layer Standards and Performance

Reviewed physical-layer standards and components, encoding, signaling, bandwidth, throughput, goodput, and latency.

Key distinctions:

- **Encoding** represents bits using an agreed pattern or code.
- **Signaling** carries the encoded information across the medium: electrical signals on copper, optical/light signals on fiber, and radio signals over wireless.
- **Bandwidth** is the link's theoretical or rated capacity.
- **Throughput** is the actual rate at which bits are transferred.
- **Goodput** is the rate of useful application data delivered, excluding protocol overhead and retransmitted data.
- **Latency** is the time taken for data to travel from source to destination.

A high-bandwidth link can still have noticeable latency. Capacity and travel time are different performance characteristics. Latency can be affected by propagation distance and medium, device processing, and queuing/congestion along the path. Interference can cause errors and retransmissions, which may add delay, but it is not the only or default explanation for latency.

**Activity evidence:** Completed Cisco's “Signal Scope” activity. The event log showed a 1 Gbps link and an observed packet arrival time of 85 ms. The activity reinforced that bandwidth does not eliminate latency and reviewed the differences among encoding, signaling, bandwidth, throughput, goodput, and latency.

**Knowledge-check response:** Correctly selected the 5 ms connection over the 85 ms connection for a real-time video call because lower latency generally reduces conversational delay and makes interaction more responsive. The explanation should emphasize reduced end-to-end delay rather than describing latency only as buffering or transfer speed.

## Practical work

- Cisco NetAcad section 3.1 check-your-understanding completed (3/3).
- Cisco NetAcad section 3.2 “Signal Scope” activity completed (7/7).
- User-provided screenshots reviewed in the study conversation show the section progress and completed activity. They have not been uploaded to this repository; no screenshot file is claimed as a committed artifact.
- No separate Module 3 Packet Tracer lab has been confirmed yet.

## Verification and troubleshooting

The section 3.1 scenario reinforced that a wireless client can successfully connect to an access point while the access point's wired uplink to the switch is still faulty. Troubleshooting should follow the actual path: wireless client to access point, then the access point's Ethernet connection to the switch.

The section 3.2 activity demonstrated that a 1 Gbps bandwidth rating does not guarantee low latency. Bandwidth describes capacity; latency describes delay. When diagnosing delay, consider propagation distance and medium, forwarding-device processing, and queuing/congestion. Check for errors or retransmissions as a possible additional contributor rather than assuming interference is always the cause.

## Knowledge check and reflection

- **Course progress:** 33% shown by Cisco after completing sections 3.0–3.2.
- **Confirmed complete:** 3.0 (2/2), 3.1 (3/3), 3.2 (7/7).
- **Understanding status:** Developing. The bandwidth-versus-latency distinction has been introduced and applied to a video-call comparison; a follow-up check will confirm the causes of latency.
- **Next action:** Continue in official sequence with **3.3 Copper Cabling**.
- Do not mark the module complete until sections 3.3–3.8 and the separate module assessment are confirmed.
