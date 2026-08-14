# Enterprise Multi-VLAN & Layer 2 Network Security Lab

A practical Cisco Packet Tracer project showcasing custom **VLSM subnetting**, **Inter-VLAN Routing (Router-on-a-Stick)**, **802.1Q trunking**, and **Layer 2 Port Security**.

---

##  Network Addressing & Topology Blueprint

* **Base Network:** `192.168.10.0/24`
* **Subnet Mask:** `255.255.255.224` (`/27`) — 30 usable host IPs per subnet.

| Component | VLAN 10 (SALES) | VLAN 20 (HR) |
| :--- | :--- | :--- |
| **Network ID** | `192.168.10.0/27` | `192.168.10.32/27` |
| **Subnet Mask** | `255.255.255.224` | `255.255.255.224` |
| **Usable IP Range** | `192.168.10.1` – `192.168.10.30` | `192.168.10.33` – `192.168.10.62` |
| **Broadcast Address** | `192.168.10.31` | `192.168.10.63` |
| **Default Gateway** | `192.168.10.1` (`g0/0.10`) | `192.168.10.33` (`g0/0.20`) |

---

## Key Configurations Implemented

### 1. Inter-VLAN Routing (Router-on-a-Stick)
* Configured subinterfaces `g0/0.10` and `g0/0.20` on Cisco Router `Router1`.
* Enabled `encapsulation dot1Q` for tagged traffic routing between isolated departments.
* Set up 802.1Q trunking on Switch1 (`g0/1`).

### 2. Layer 2 Port Security
* Enforced access controls on client ports (`Fa0/1 - 4`).
* Bound connected hardware dynamically using `switchport port-security mac-address sticky`.
* Set maximum host capacity to `1` per port with `violation shutdown` enforcement.

---

## 🔍 Verification & Testing
* Validated cross-VLAN communication with successful ICMP pings between Sales (`192.168.10.10`) and HR (`192.168.10.40`).
* Inspected routing tables via Cisco IOS `show ip route` to verify connected (`C`) and local (`L`) routes.
* Confirmed VLAN segmentation and port allocations using `show vlan brief`.
