# Network Lab: VLAN Trunking, STP Root Guard, and DHCP Snooping

## 1. Lab Instructions

### Objective

Design and configure a campus access-to-distribution network segment using 802.1Q VLAN trunking, Spanning Tree Protocol (STP) Root Guard, and DHCP Snooping.

By the end of the lab, you will verify VLAN traffic segmentation, help prevent unauthorized switches from becoming the STP root bridge, and block rogue DHCP servers connected to untrusted access ports.

### Topology

**Devices**

- `Dist-SW1` — Distribution switch
- `Access-SW1` — Access switch
- `Access-SW2` — Access switch
- `R1` — Router providing DHCP and inter-VLAN routing
- `PC1` — Connected to `Access-SW1`, VLAN 10
- `PC2` — Connected to `Access-SW2`, VLAN 20
- `Rogue-PC` — Connected to `Access-SW1`, VLAN 10; used to simulate an unauthorized DHCP server

### VLAN and Addressing Plan

| VLAN | Name | Subnet | Gateway | Purpose |
|---|---|---|---|---|
| 10 | Staff | `10.10.10.0/24` | `10.10.10.1` | Staff devices |
| 20 | Engineering | `10.10.20.0/24` | `10.10.20.1` | Engineering devices |
| 99 | Native_Mgmt | `10.10.99.0/24` | — | Native and management VLAN |

VLAN 99 is not used for end-user traffic. Configure it as the native VLAN on every trunk.

### Part A: Create VLANs and Configure Trunks

1. Create VLANs 10, 20, and 99 on `Dist-SW1`, `Access-SW1`, and `Access-SW2`.
2. Name the VLANs `Staff`, `Engineering`, and `Native_Mgmt`.
3. Configure the links between each access switch and `Dist-SW1` as 802.1Q trunks.
4. Allow VLANs 10, 20, and 99 on each trunk, and set VLAN 99 as the native VLAN on both ends.
5. Configure the link between `Dist-SW1` and `R1` as a trunk so the router can serve both VLANs.

### Part B: Configure Access Ports and DHCP on R1

1. Configure router subinterfaces on `R1` for VLANs 10 and 20:
   - VLAN 10 gateway: `10.10.10.1/24`
   - VLAN 20 gateway: `10.10.20.1/24`
2. Configure DHCP pools named `STAFF_POOL` and `ENG_POOL`, using `8.8.8.8` as the DNS server.
3. Exclude addresses `.1` through `.10` from each subnet.
4. Assign `PC1` and `Rogue-PC` ports on `Access-SW1` to VLAN 10.
5. Assign the `PC2` port on `Access-SW2` to VLAN 20.

### Part C: Configure STP Root Guard

1. Configure `Dist-SW1` as the preferred STP root bridge for VLANs 10 and 20.
2. Enable Root Guard on the `Dist-SW1` ports that connect to `Access-SW1` and `Access-SW2`.
3. Do not enable Root Guard on ordinary PC-facing access ports.

If a downstream switch sends a superior BPDU, Root Guard places the affected port into the `root-inconsistent` state to prevent that switch from taking over as root.

### Part D: Configure DHCP Snooping

1. Enable DHCP Snooping globally and for VLANs 10 and 20 on the switches.
2. On `Dist-SW1`, trust only the port connected to the legitimate DHCP server, `R1`.
3. On each access switch, trust the uplink connected to `Dist-SW1`, so legitimate DHCP replies can reach clients.
4. Leave PC-facing ports untrusted. Apply a DHCP packet rate limit, such as 10 packets per second, where supported.

### Part E: Verify the Configuration

1. Confirm that `PC1` and `PC2` receive valid addresses from their respective DHCP pools.
2. Test that a rogue DHCP server connected to an untrusted access port cannot provide invalid leases.
3. Inspect trunk traffic with Wireshark, or use switch `show` commands to check VLAN tags and DHCP behavior.
4. Answer the questions in [Section 3](#3-answers-to-lab-questions).

---

## 2. Reference Configurations and Troubleshooting

These examples use sample interface names. Replace them with the interface names in your topology. Some switch models do not support the `switchport trunk encapsulation dot1q` command; omit it if the switch accepts 802.1Q trunks by default.

### Dist-SW1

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
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
 no shutdown
exit

! Example: Gi0/1 connects to R1
interface GigabitEthernet0/1
 ip dhcp snooping trust
exit

! Example: Gi0/2 and Gi0/3 connect to access switches
interface range GigabitEthernet0/2 - 3
 spanning-tree guard root
exit

spanning-tree vlan 10,20 priority 4096
end
```

### Access-SW1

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

! Example: Gi0/1 connects to Dist-SW1
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
 ip dhcp snooping trust
 no shutdown
exit

! Example: Gi1/0 connects to PC1
interface GigabitEthernet1/0
 switchport mode access
 switchport access vlan 10
 ip dhcp snooping limit rate 10
 spanning-tree portfast
 no shutdown
exit

! Example: Gi1/1 connects to Rogue-PC
interface GigabitEthernet1/1
 switchport mode access
 switchport access vlan 10
 ip dhcp snooping limit rate 10
 spanning-tree portfast
 no shutdown
exit
end
```

### Access-SW2

Use the same VLAN and uplink configuration as `Access-SW1`. Assign the PC-facing port to VLAN 20:

```text
interface GigabitEthernet1/0
 switchport mode access
 switchport access vlan 20
 ip dhcp snooping limit rate 10
 spanning-tree portfast
 no shutdown
```

### R1: DHCP and Inter-VLAN Routing

```text
enable
configure terminal

interface GigabitEthernet0/0
 no shutdown
exit

interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 10.10.10.1 255.255.255.0
exit

interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 10.10.20.1 255.255.255.0
exit

interface GigabitEthernet0/0.99
 encapsulation dot1Q 99 native
 no shutdown
exit

ip dhcp excluded-address 10.10.10.1 10.10.10.10
ip dhcp excluded-address 10.10.20.1 10.10.20.10

ip dhcp pool STAFF_POOL
 network 10.10.10.0 255.255.255.0
 default-router 10.10.10.1
 dns-server 8.8.8.8
exit

ip dhcp pool ENG_POOL
 network 10.10.20.0 255.255.255.0
 default-router 10.10.20.1
 dns-server 8.8.8.8
exit

end
```

### Verification Commands

- `show interfaces trunk` — Checks trunk status, native VLAN, and allowed VLANs.
- `show vlan brief` — Checks VLANs and access-port assignments.
- `show spanning-tree vlan 10` — Checks the STP root bridge and port states.
- `show spanning-tree inconsistent-ports` — Checks for ports in an inconsistent state.
- `show ip dhcp snooping` — Checks DHCP Snooping status and trusted interfaces.
- `show ip dhcp snooping binding` — Displays learned client IP, MAC, VLAN, and interface bindings.

### Common Troubleshooting

**A PC does not receive a DHCP address**

- Check that DHCP Snooping is enabled globally and for the client's VLAN.
- Confirm that the router-facing port on `Dist-SW1` is trusted.
- Confirm that the access-switch uplink toward `Dist-SW1` is trusted.
- Check the client's VLAN assignment with `show vlan brief`.
- Confirm that the router subinterface and DHCP pool use the correct subnet.

**A native VLAN mismatch appears**

- Configure native VLAN 99 on both ends of every trunk.
- Confirm that VLAN 99 exists on the switches.
- Check the trunk settings with `show interfaces trunk`.

**A port enters the `root-inconsistent` state**

- Check which port received a superior BPDU with `show spanning-tree inconsistent-ports`.
- Check the downstream switch configuration and remove the unexpected superior BPDU.
- After superior BPDUs stop arriving, STP automatically allows the port to recover.

**PC1 and PC2 cannot communicate across VLANs**

- Confirm that VLANs 10 and 20 are allowed on the trunks.
- Confirm that the router subinterfaces are up and use the correct IP addresses.
- Confirm that each PC received an address and gateway from the correct DHCP pool.

---

## 3. Answers to Lab Questions

**Question 1: Why change the native VLAN from VLAN 1, and why must it match on both ends of a trunk?**

Using a separate native VLAN reduces reliance on the default VLAN for untagged trunk traffic. Matching the native VLAN on both ends ensures untagged frames are assigned to the same VLAN and helps prevent native VLAN mismatch errors.

**Question 2: What happens when a Root Guard port receives a superior BPDU, and how does it recover?**

The port enters the `root-inconsistent` state and stops forwarding, preventing the downstream switch from becoming the root bridge. When the superior BPDUs stop, the port automatically returns to normal STP operation.

**Question 3: Why does DHCP Snooping drop server replies from an untrusted port?**

DHCP Snooping allows server replies such as `DHCPOFFER` and `DHCPACK` only from trusted ports. Dropping replies from untrusted ports helps prevent an unauthorized DHCP server from assigning clients false network settings.

---
