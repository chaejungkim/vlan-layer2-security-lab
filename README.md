# Network Lab: Configuring VLAN Trunking, STP Root Guard, and DHCP Snooping

## 1. Complete Lab Instructions

### Objective
In this lab, you will design and configure a campus access-to-distribution network segment that implements 802.1Q VLAN trunking, Spanning Tree Protocol (STP) Root Guard, and DHCP Snooping. By the end of the lab, you will verify trunk traffic segmentation, prevent unauthorized switches from becoming the STP root bridge, and block rogue DHCP servers on untrusted access ports.

### Lab Topology & Addressing Plan
**Devices:**
- `Dist-SW1` (Cisco IOS Layer 2/3 Switch)
- `Access-SW1` (Cisco IOS Layer 2 Switch)
- `Access-SW2` (Cisco IOS Layer 2 Switch)
- `R1` (Cisco IOS Router acting as DHCP Server and Default Gateway)
- `PC1` (Connected to `Access-SW1`, VLAN 10 - Staff)
- `PC2` (Connected to `Access-SW2`, VLAN 20 - Engineering)
- `Rogue-PC` (Connected to `Access-SW1`, VLAN 10 - Simulating unauthorized DHCP server / rogue switch)

**VLAN & Subnet Allocation:**
- **VLAN 10 (Staff):** `10.10.10.0/24`, Gateway: `10.10.10.1`, DHCP Pool: `STAFF_POOL`
- **VLAN 20 (Engineering):** `10.10.20.0/24`, Gateway: `10.10.20.1`, DHCP Pool: `ENG_POOL`
- **VLAN 99 (Native/Management):** `10.10.99.0/24` (Unused for end-user data; set as native VLAN on trunks)

### Part A: Create VLANs and Configure Trunk Links
1. On `Dist-SW1`, `Access-SW1`, and `Access-SW2`, create VLAN 10, VLAN 20, and VLAN 99 and assign descriptive names (`Staff`, `Engineering`, and `Native_Mgmt`).
2. Configure the uplink interfaces connecting `Access-SW1` and `Access-SW2` to `Dist-SW1` as 802.1Q trunks, explicitly allowing VLANs 10, 20, 99 and setting VLAN 99 as the native VLAN on all trunk ports.
3. Configure the router-facing link on `Dist-SW1` as an 802.1Q trunk (or subinterfaces on `R1`) so `R1` can serve DHCP leases and route between VLAN 10 and VLAN 20.

### Part B: Configure Access Ports and DHCP Services on R1
1. On `R1`, configure subinterfaces for VLAN 10 (`10.10.10.1/24`) and VLAN 20 (`10.10.20.1/24`), and configure two DHCP pools (`STAFF_POOL` and `ENG_POOL`) with default routers and DNS servers (`8.8.8.8`). Exclude `.1` through `.10` in each subnet.
2. Assign `PC1` and `Rogue-PC` ports on `Access-SW1` to VLAN 10 in access mode (`switchport mode access`).
3. Assign `PC2` port on `Access-SW2` to VLAN 20 in access mode.

### Part C: Implement STP Root Guard
1. Set `Dist-SW1` as the preferred STP root bridge for VLANs 10 and 20 (e.g., priority `4096` or `spanning-tree vlan 10,20 root primary`).
2. Enable STP Root Guard (`spanning-tree guard root`) on the switch ports facing `Access-SW1` and `Access-SW2` (and any downstream access ports) so an attached device cannot take over the root bridge role.

### Part D: Implement DHCP Snooping
1. Enable DHCP Snooping globally (`ip dhcp snooping`) and for VLANs 10 and 20 (`ip dhcp snooping vlan 10,20`).
2. Configure the uplink port leading toward `R1` (the legitimate DHCP server) as a trusted DHCP snooping port (`ip dhcp snooping trust`).
3. Leave access ports facing `PC1`, `PC2`, and `Rogue-PC` as untrusted (the default), and apply a DHCP packet rate limit (e.g., `ip dhcp snooping limit rate 10`) on access ports.

### Part E: Verification & Lab Questions
1. Verify that `PC1` and `PC2` receive valid IP addresses via DHCP, while `Rogue-PC` acting as a rogue DHCP server cannot lease invalid IP addresses to `PC1`.
2. Capture traffic on a trunk or access link using Wireshark (or inspect switch `show` outputs) to confirm 802.1Q tagging and DHCP packet behavior.
3. Answer the following lab questions:
   - **Question 1:** Why is changing the native VLAN away from VLAN 1 and matching it across both ends of a trunk important?
   - **Question 2:** What happens to a port configured with STP Root Guard if it receives a superior BPDU claiming a lower root bridge ID, and how does the port recover?
   - **Question 3:** Why does DHCP Snooping drop DHCPOFFER or DHCPACK packets received on an untrusted port?

---

## 2. Solutions Guide & Common Troubleshooting

### Reference Configuration (Dist-SW1)
```text
enable
configure terminal
vlan 10
 name Staff
vlan 20
 name Engineering
vlan 99
 name Native_Mgmt
exit
ip dhcp snooping
ip dhcp snooping vlan 10,20
interface range GigabitEthernet0/1 - 3
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
 no shutdown
exit
interface GigabitEthernet0/1
 ip dhcp snooping trust
exit
interface range GigabitEthernet0/2 - 3
 spanning-tree guard root
exit
spanning-tree vlan 10,20 priority 4096
end
