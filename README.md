# Hospital Network Segmentation Lab (Cisco Packet Tracer)

A hands-on healthcare networking lab demonstrating VLAN segmentation, Router-on-a-Stick inter-VLAN routing, and Extended Access Control Lists (ACLs) to isolate sensitive clinical and pharmacy systems from medical IoT devices and guest Wi-Fi.

## Why This Matters in Healthcare IT
Hospitals and clinics must protect patient data (PHIPA) and prevent lateral movement from untrusted devices. Without segmentation, a compromised guest laptop or medical IoT device can reach pharmacy dispensing or clinical workstations.

## Network Topology (Text Overview)
```text
                    [Hospital-R1] (Cisco 2911)
                    Gig0/0 (.10, .20, .30, .40)
                                |
                          802.1Q Trunk
                        (VLANs 10,20,30,40)
                                |
                    [Hospital-SW1] (Cisco 2960)
                    Gig0/1 (Trunk)
         +------------+------------+------------+
         |            |            |            |
       Fa0/1        Fa0/2        Fa0/3        Fa0/4
      VLAN 10      VLAN 20      VLAN 30      VLAN 40
    Clinical-PC  Pharmacy-PC  MedIoT-Device Guest-Laptop
```

## VLAN & IP Addressing Plan

| VLAN ID | Department | Subnet | Default Gateway | Sample Host |
| --- | --- | --- | --- | --- |
| 10 | Clinical | `192.168.10.0/24` | `192.168.10.1` | `192.168.10.10` (`Clinical-PC`) |
| 20 | Pharmacy | `192.168.20.0/24` | `192.168.20.1` | `192.168.20.10` (`Pharmacy-PC`) |
| 30 | Medical-IoT | `192.168.30.0/24` | `192.168.30.1` | `192.168.30.10` (`MedIoT-Device`) |
| 40 | Guest-WiFi | `192.168.40.0/24` | `192.168.40.1` | `192.168.40.10` (`Guest-Laptop`) |

## Key Configurations
- **Switch (`Hospital-SW1`, Cisco 2960)**: Created VLANs 10, 20, 30, and 40, assigned access ports (`Fa0/1`–`Fa0/4`), and configured `Gig0/1` as an 802.1Q trunk with VLAN pruning (`switchport trunk allowed vlan 10,20,30,40`).
- **Router (`Hospital-R1`, Cisco 2911)**: Configured Router-on-a-Stick subinterfaces (`Gig0/0.10`–`Gig0/0.40`) and applied Extended Named ACLs inbound closest to the source:
  - `GUEST-IN` (on `Gig0/0.40`): Denies Guest Wi-Fi from reaching Clinical, Pharmacy, and Medical-IoT; permits external traffic.
  - `MEDIOT-IN` (on `Gig0/0.30`): Permits Medical-IoT to send data to Clinical; denies access to Pharmacy and Guest Wi-Fi.

## Verification & Testing

| Test | Source → Destination | Expected | Result |
| --- | --- | --- | --- |
| Baseline (before ACLs) | `Guest-Laptop` → `Pharmacy-PC` | Reachable | Pass (Confirmed exposure) |
| Post-ACL Test 1 | `Guest-Laptop` → `Pharmacy-PC` | Blocked | Pass (`Destination host unreachable`) |
| Post-ACL Test 2 | `MedIoT-Device` → `Pharmacy-PC` | Blocked | Pass (`Destination host unreachable`) |
| Post-ACL Test 3 | `MedIoT-Device` → `Clinical-PC` | Allowed | Pass (Replies received) |
| Post-ACL Test 4 | `Clinical-PC` → `Pharmacy-PC` | Allowed | Pass (Replies received) |

## Troubleshooting Note
During testing, `MedIoT-Device` returned `Request timed out` instead of `Destination host unreachable` when pinging other VLANs. Checking `ipconfig` revealed the default gateway was set to `.10` instead of `.1`. Correcting the gateway immediately restored expected routing and ACL enforcement.

## Tools Used
- Cisco Packet Tracer (Cisco 2960 Switch, Cisco 2911 Router)
- Cisco IOS CLI (VLANs, 802.1Q Trunking, Router-on-a-Stick, Extended Named ACLs)

## Screenshots
All verification screenshots are stored separately in the [`screenshots/`](screenshots/) folder:
- [Network Topology](screenshots/topology.png)
- [Baseline Ping (Before ACLs)](screenshots/baseline-ping.png)
- [Post-ACL Test: Guest-Laptop → Pharmacy-PC (Blocked)](screenshots/acl-test-guest.png)
- [Post-ACL Test: MedIoT-Device → Pharmacy-PC (Blocked) & Clinical-PC (Allowed)](screenshots/acl-test-mediot.png)
- [Post-ACL Test: Clinical-PC → Pharmacy-PC (Allowed)](screenshots/acl-test-clinical.png)
- [Combined ACL Verification Tests](screenshots/acl-tests.png)
- [Router `show access-lists` Output](screenshots/show-access-lists.png)
