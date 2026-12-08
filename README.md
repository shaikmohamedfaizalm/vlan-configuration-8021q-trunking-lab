# VLAN Configuration and 802.1Q Trunking Lab

## Project Overview

This project demonstrates departmental network segmentation using Virtual LANs (VLANs) and IEEE 802.1Q trunking in a simulated networking environment.

Two departmental VLANs were created:

- VLAN 10 – HR
- VLAN 20 – SALES

Switch access ports were assigned to their respective VLANs, and trunk operation was verified between switches. Windows virtual clients were used to test connectivity between systems within the same VLAN using ICMP ping.

## Project Objectives

- Understand VLAN-based network segmentation.
- Create and name departmental VLANs.
- Assign switch ports to VLANs.
- Understand IEEE 802.1Q trunking.
- Verify trunk status and active VLANs.
- Configure and inspect Windows IPv4 settings.
- Test client connectivity using ICMP ping.

## Lab Environment

- Network lab: PNETLab
- Virtual client environment: QEMU
- Client operating system: Windows
- Network devices: Virtual Ethernet switches
- Switching concepts: VLAN and 802.1Q trunking

## Network Topology

The topology contains four Windows client systems and multiple interconnected switches.

| Department | VLAN ID | Client IP addresses |
|---|---:|---|
| HR | 10 | 10.0.0.10, 10.0.0.20 |
| SALES | 20 | 20.0.0.10, 20.0.0.20 |

See `topology/vlan-network-topology.png`.

## IP Addressing Table

| Device | VLAN | IP Address | Subnet Mask | Default Gateway |
|---|---:|---|---|---|
| HR PC 1 | 10 | 10.0.0.10 | 255.0.0.0 | 10.0.0.1 |
| HR PC 2 | 10 | 10.0.0.20 | 255.0.0.0 | 10.0.0.1 |
| SALES PC 1 | 20 | 20.0.0.10 | 255.0.0.0 | 20.0.0.1 |
| SALES PC 2 | 20 | 20.0.0.20 | 255.0.0.0 | 20.0.0.1 |

The addressing information is documented from the Windows client screenshots.

## VLAN Configuration

The following commands are visible in the lab evidence:

```cisco
vlan 10
name HR

vlan 20
name SALES

exit

do show vlan brief
```

## Switch Port Assignments

### SW1

| VLAN | Name | Port |
|---|---|---|
| 10 | HR | Et0/0 |
| 20 | SALES | Et0/1 |
| 1 | Default | Et0/2, Et0/3 |

### SW2

| VLAN | Name | Port |
|---|---|---|
| 10 | HR | Et0/0 |
| 20 | SALES | Et0/1 |
| 1 | Default | Et0/3 |

## Trunk Verification

Command used:

```cisco
show interfaces trunk
```

Observed trunk details:

| Parameter | Result |
|---|---|
| Interface | Et0/2 |
| Encapsulation | 802.1Q |
| Status | Trunking |
| Native VLAN | 1 |
| Allowed VLANs | 1–4094 |
| Active VLANs | 1, 10, 20 |
| STP forwarding VLANs | 1, 10, 20 |

The screenshots confirm operational trunk status on the switches shown.

## Implementation Steps

1. Created VLAN 10 and named it HR.
2. Created VLAN 20 and named it SALES.
3. Assigned switch access ports to the respective VLANs.
4. Verified VLAN membership using `show vlan brief`.
5. Checked trunk operation using `show interfaces trunk`.
6. Inspected Windows client IP configuration using `ipconfig`.
7. Tested connectivity between HR clients.
8. Tested connectivity between SALES clients.

## Verification and Testing

### HR Connectivity

Source: `10.0.0.10`

Destination: `10.0.0.20`

```cmd
ping 10.0.0.20
```

Result: 4 packets sent, 4 received, 0 lost.

### SALES Connectivity

Source: `20.0.0.10`

Destination: `20.0.0.20`

```cmd
ping 20.0.0.20
```

Result: 4 packets sent, 4 received, 0 lost.

Both same-VLAN connectivity tests were successful.

## Screenshots

### VLAN Creation

![VLAN Creation](screenshots/01-vlan-creation.png)

### SW1 VLAN Verification

![SW1 VLAN Verification](screenshots/02-sw1-vlan-verification.png)

### SW2 VLAN Verification

![SW2 VLAN Verification](screenshots/03-sw2-vlan-verification.png)

### Trunk Verification

![Trunk Verification](screenshots/04-sw1-trunk-verification.png)

### HR Connectivity

![HR Connectivity](screenshots/06-hr-pc-connectivity.png)

### SALES Connectivity

![SALES Connectivity](screenshots/07-sales-pc-connectivity.png)

## Learning Outcomes

- Understanding VLAN creation and naming.
- Departmental network segmentation.
- Access port assignment.
- IEEE 802.1Q trunking.
- VLAN membership and trunk verification.
- Windows IPv4 configuration.
- ICMP-based connectivity testing.
- Basic switch troubleshooting and verification.

## Project Classification

Hands-on networking lab / simulated implementation.

This project demonstrates practical switching concepts in a lab environment and is not presented as a production network deployment.

## Future Improvements

The following are proposed extensions, not features demonstrated in the original lab:

- Implement inter-VLAN routing.
- Configure a router-on-a-stick or Layer 3 switch.
- Test communication between different VLANs.
- Restrict trunk allowed VLANs to the required VLAN IDs.
- Review subnet design and use appropriately sized subnets.
- Save complete switch configurations.
- Add additional troubleshooting and verification tests.

---

**Project Focus:** VLANs | Switching | 802.1Q | Trunking | Network Connectivity Testing
