<div align="center">

# 🚫 Switch Port Security: Violation Mode "Shutdown"
### Shutdown vs Restrict vs Protect on a Cisco 2950-24 – Cisco Packet Tracer

![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-Lab-blue?style=for-the-badge)
![CCNA](https://img.shields.io/badge/CCNA-CCNP-orange?style=for-the-badge)
![Port Security](https://img.shields.io/badge/Layer%202-Port%20Security-red?style=for-the-badge)
![Switching](https://img.shields.io/badge/Topic-Switching-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

</div>

---

## 📑 Table of Contents
1. [Project Overview](#-project-overview)
2. [Objectives](#-objectives)
3. [Topology](#-topology)
4. [Port Plan](#-port-plan)
5. [Theory: Violation Modes](#-theory-violation-modes)
6. [Configuration](#-configuration)
7. [Stage-by-Stage Verification](#-stage-by-stage-verification)
8. [Why Fa0/1 Went into Shutdown](#-why-fa01-went-into-shutdown)
9. [Violation Modes Compared](#-violation-modes-compared)
10. [Key Takeaways](#-key-takeaways)
11. [Troubleshooting & Recovery](#-troubleshooting--recovery)
12. [Possible Improvements](#-possible-improvements)
13. [Files in this Repository](#-files-in-this-repository)
14. [Author](#-author)

---

## 🎯 Project Overview

Port security limits which devices can use a switch port. What happens **when a violation occurs** is decided by the **violation mode**.

In this lab, one Cisco **2950-24** switch (`Switch0`) connects three PCs. Each port uses **sticky MAC learning**, and each has a different violation mode, so the three reactions can be compared on the same switch. The main test is on **Fa0/1 (shutdown)**: a second device appears on a port that allows only one MAC address, and the switch disables the port.

| Item | Detail |
|---|---|
| Platform | Cisco Packet Tracer |
| Devices | 1 × Cisco 2950-24 switch, 3 × PC-PT |
| Port learning | Sticky MAC on all three ports |
| Fa0/1 | Violation **shutdown**, maximum **1** MAC |
| Fa0/2 | Violation **restrict**, maximum **3** MACs |
| Fa0/3 | Violation **protect**, maximum **3** MACs |
| Test result | Fa0/1 → **Secure-shutdown**, violation count 1 |

---

## 🎯 Objectives

- ✅ Enable port security on three access ports
- ✅ Use **sticky learning** so the switch learns and saves each MAC address
- ✅ Configure **shutdown**, **restrict** and **protect** on separate ports
- ✅ Trigger a violation on the shutdown port
- ✅ Read the verification output and the topology result
- ✅ Compare the three modes side by side

---

## 🗺️ Topology

```
                      ┌────────────────────┐
                      │ PC1                │
                      │ 000a.f371.93aa     │
                      └─────────┬──────────┘
                                │ Fa0/1   🔴 shut down after violation
                                │ shutdown · max 1 · sticky
                          ┌─────┴─────┐
 ┌────────────────────┐   │ Switch0   │   ┌────────────────────┐
 │ PC0                ├───┤ 2950-24   ├───┤ PC2                │
 │ 0090.0ce7.2ab7     │   └───────────┘   │ 0007.ec51.2ae9     │
 └────────────────────┘                   └────────────────────┘
              Fa0/2                                 Fa0/3
              restrict · max 3 · sticky             protect · max 3 · sticky
```

![Topology](topology.png)

> 🔴 In the Packet Tracer topology, the Fa0/1 link shows **red** after the violation, which matches the Secure-shutdown status.

---

## 🧾 Port Plan

| Port | Device | Device MAC | Max MACs | Violation Mode | Sticky MAC learned |
|---|---|---|---|---|---|
| **Fa0/1** | PC1 | 000a.f371.93aa | **1** | **Shutdown** | 000A.F371.93AA |
| Fa0/2 | PC0 | 0090.0ce7.2ab7 | 3 | Restrict | 0090.0CE7.2AB7 |
| Fa0/3 | PC2 | 0007.ec51.2ae9 | 3 | Protect | 0007.EC51.2AE9 |

---

## 📚 Theory: Violation Modes

A violation happens when:
1. A frame arrives from a MAC address that is not in the secure list **and** the list is already full (maximum reached), or
2. A secure MAC address is seen on another secure port in the same VLAN.

| Mode | What the switch does |
|---|---|
| **Protect** | Drops frames from unknown MACs. No log, no counter, port stays up. |
| **Restrict** | Drops frames, sends a syslog message, increments the violation counter. Port stays up. |
| **Shutdown** (default) | Puts the port in **err-disabled** state. Sends a log message and increments the counter. |

### Requirements and defaults

| Item | Value |
|---|---|
| Port type | Must be **static access** (or static trunk) |
| Default maximum | 1 MAC address |
| Default violation mode | shutdown |
| Aging | 0 (secure addresses do not age out) |

> 💡 Because **maximum 1** and **violation shutdown** are the defaults, neither line appears in the running config of Fa0/1.

---

## ⚙️ Configuration

### 🔹 First attempt on Fa0/1: rejected

```text
Switch(config)#interface fastEthernet 0/1
Switch(config-if)#switchport port-security
Command rejected: FastEthernet0/1 is a dynamic port.
```

| Message | Meaning |
|---|---|
| `Command rejected ... dynamic port` | Port security cannot be enabled while the port can still negotiate a mode |
| Fix | Set `switchport mode access` first |

### 🔹 Fa0/1: Shutdown mode (focus of this lab)

```cisco
Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport port-security
Switch(config-if)# switchport port-security mac-address sticky
Switch(config-if)# switchport port-security violation shutdown
```

### 🔹 Fa0/2: Restrict mode

```cisco
Switch(config)# interface fastEthernet 0/2
Switch(config-if)# switchport mode access
Switch(config-if)# switchport port-security
Switch(config-if)# switchport port-security maximum 3
Switch(config-if)# switchport port-security mac-address sticky
Switch(config-if)# switchport port-security violation restrict
```

### 🔹 Fa0/3: Protect mode

```cisco
Switch(config)# interface fastEthernet 0/3
Switch(config-if)# switchport mode access
Switch(config-if)# switchport port-security
Switch(config-if)# switchport port-security maximum 3
Switch(config-if)# switchport port-security mac-address sticky
Switch(config-if)# switchport port-security violation protect
```

> ⚠️ The original topology box shows `maximum 3` on Fa0/1 as well, but the switch is actually running Fa0/1 with **maximum 1** (see Stage 3). The config above uses the real behaviour. If Fa0/1 truly had maximum 3, the second device would have been learned instead of causing a violation.

---

## ✅ Stage-by-Stage Verification

### 🧪 Stage 1: Running configuration

```text
Switch#show running-config
interface FastEthernet0/1
 switchport mode access
 switchport port-security
 switchport port-security mac-address sticky
 switchport port-security mac-address sticky 000A.F371.93AA
!
interface FastEthernet0/2
 switchport mode access
 switchport port-security
 switchport port-security maximum 3
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 switchport port-security mac-address sticky 0090.0CE7.2AB7
!
interface FastEthernet0/3
 switchport mode access
 switchport port-security
 switchport port-security maximum 3
 switchport port-security mac-address sticky
 switchport port-security violation protect
 switchport port-security mac-address sticky 0007.EC51.2AE9
```

| Line | Meaning |
|---|---|
| Fa0/1 has **no** `maximum` and **no** `violation` line | Defaults apply: maximum 1 and violation shutdown |
| `mac-address sticky 000A.F371.93AA` on Fa0/1 | PC1's MAC was learned and saved automatically |
| `maximum 3` on Fa0/2 and Fa0/3 | Up to three devices allowed on those ports |
| `violation restrict` / `violation protect` | The other two modes are set explicitly |
| Each port has one sticky MAC | Each port learned its own PC |

---

### 🧪 Stage 2: Port security summary

```text
Switch#show port-security
Secure Port  MaxSecureAddr  CurrentAddr  SecurityViolation  Security Action
                (Count)       (Count)        (Count)
--------------------------------------------------------------------
      Fa0/1          1            1               1              Shutdown
      Fa0/2          3            1               0              Restrict
      Fa0/3          3            1               0              Protect
--------------------------------------------------------------------
```

| Column | Meaning |
|---|---|
| `Fa0/1 MaxSecureAddr 1` | Only one MAC is allowed on Fa0/1 |
| `Fa0/1 SecurityViolation 1` | ⚠️ **One violation has happened on Fa0/1** |
| `Security Action Shutdown` | The configured reaction on Fa0/1 |
| Fa0/2 and Fa0/3 violation = 0 | No violation on these ports |
| `CurrentAddr 1` on all ports | Each port has learned one MAC |

---

### 🧪 Stage 3: Fa0/1 details (the shutdown port)

```text
Switch#show port-security interface fastEthernet 0/1
Port Security              : Enabled
Port Status                : Secure-shutdown
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 0
Sticky MAC Addresses       : 1
Last Source Address:Vlan   : 0090.0CE7.2AB7:1
Security Violation Count   : 1
```

| Line | Meaning |
|---|---|
| `Port Status Secure-shutdown` | 🔴 The port has been **disabled** by port security |
| `Violation Mode Shutdown` | The reaction that caused it |
| `Maximum 1 / Total 1` | The secure list was already full (PC1's MAC) |
| `Sticky MAC Addresses 1` | The saved MAC is PC1's (000A.F371.93AA) |
| `Last Source Address 0090.0CE7.2AB7:1` | The MAC that **caused** the violation. It is a different device (PC0's MAC). |
| `Security Violation Count 1` | One violation event. Shutdown counts once because the port goes down right away. |

---

### 🧪 Stage 4: Fa0/2 and Fa0/3 details (the ports that stayed up)

```text
Switch#show port-security interface fastEthernet 0/3
Port Status                : Secure-up
Violation Mode             : Protect
Maximum MAC Addresses      : 3
Total MAC Addresses        : 1
Sticky MAC Addresses       : 1
Last Source Address:Vlan   : 0007.EC51.2AE9:1
Security Violation Count   : 0

Switch#show port-security interface fastEthernet 0/2
Port Status                : Secure-up
Violation Mode             : Restrict
Maximum MAC Addresses      : 3
Total MAC Addresses        : 1
Sticky MAC Addresses       : 1
Last Source Address:Vlan   : 0090.0CE7.2AB7:1
Security Violation Count   : 0
```

| Line | Meaning |
|---|---|
| `Secure-up` | The port works normally |
| `Maximum 3 / Total 1` | Two more MACs could still be learned |
| `Last Source Address` | The legitimate device on each port (PC2 on Fa0/3, PC0 on Fa0/2) |
| `Violation Count 0` | No violation was triggered on these ports in this test |

---

### 🧪 Stage 5: Side-by-side result

| Item | Fa0/1 | Fa0/2 | Fa0/3 |
|---|---|---|---|
| Mode | **Shutdown** | Restrict | Protect |
| Maximum | **1** | 3 | 3 |
| Status | 🔴 **Secure-shutdown** | 🟢 Secure-up | 🟢 Secure-up |
| Sticky MAC | 000A.F371.93AA | 0090.0CE7.2AB7 | 0007.EC51.2AE9 |
| Last source MAC | **0090.0CE7.2AB7** (intruder) | 0090.0CE7.2AB7 | 0007.EC51.2AE9 |
| Violations | **1** | 0 | 0 |

---

## 🔍 Why Fa0/1 Went into Shutdown

```
Step 1  Fa0/1 allows 1 MAC address (default maximum)
Step 2  PC1 connects → its MAC (000A.F371.93AA) is learned as sticky → list full (1 of 1)
Step 3  A different device (MAC 0090.0CE7.2AB7) sends traffic on Fa0/1
Step 4  The new MAC is not in the list and the list is full → VIOLATION
Step 5  Violation mode = shutdown → port status Secure-shutdown, violation count = 1
```

If Fa0/1 had been set to `maximum 3`, step 4 would not have been a violation. The new device would simply have been learned as a second sticky address.

---

## ⚖️ Violation Modes Compared

| Mode | Drops unknown-MAC traffic | Syslog | Violation counter | Port disabled | Port in this lab |
|---|---|---|---|---|---|
| **Shutdown** | ✅ (port is down) | ✅ | ✅ | ✅ err-disabled | Fa0/1 |
| **Restrict** | ✅ | ✅ | ✅ | ❌ | Fa0/2 |
| **Protect** | ✅ | ❌ | ❌ | ❌ | Fa0/3 |

> 📝 On a real Catalyst switch, shutdown mode also prints `%PORT_SECURITY-2-PSECURE_VIOLATION` and `%PM-4-ERR_DISABLE` messages, and `show interfaces status` lists the port as `err-disabled`. These log lines are not part of the screenshots in this lab.

---

## 🏆 Key Takeaways

| # | Takeaway |
|---|---|
| 1 | Port security needs a **static access** port. A dynamic port rejects the command. |
| 2 | **Sticky** learning saves the learned MAC in the running config. Save the config to keep it after a reload. |
| 3 | The **maximum** setting decides when a violation happens. |
| 4 | **Shutdown** is the strongest mode: it disables the whole port. |
| 5 | **Restrict** gives visibility (log and counter) without cutting the port. |
| 6 | **Protect** is silent. It gives no log and no counter on real switches. |
| 7 | `Last Source Address` in `show port-security interface` tells you which MAC caused the violation. |
| 8 | Always compare your config against the verification output. They can differ (for example, the maximum value on Fa0/1). |

---

## 🛠️ Troubleshooting & Recovery

### Recovering a port in Secure-shutdown (recommended steps, not part of the screenshots)

```cisco
! 1. Remove the unauthorised device
! 2. Bounce the port
Switch(config)# interface fastEthernet 0/1
Switch(config-if)# shutdown
Switch(config-if)# no shutdown

! 3. If the legitimate PC changed, clear the old sticky address
Switch# clear port-security sticky interface fastEthernet 0/1
```

### Automatic recovery (optional)

```cisco
Switch(config)# errdisable recovery cause psecure-violation
Switch(config)# errdisable recovery interval 300
```

| Problem | Likely Cause | Fix |
|---|---|---|
| `Command rejected ... dynamic port` | Port is not in access mode | `switchport mode access` first |
| Port stays down after removing the intruder | err-disabled state remains | `shutdown` then `no shutdown` |
| Legitimate PC blocked after replacement | Old sticky MAC still saved | `clear port-security sticky interface fa0/1` |
| Port security not active on a port | `switchport port-security` is missing | Add it (see the Fa0/4 note below) |
| Sticky MAC lost after reload | Config not saved | `copy running-config startup-config` |

> ⚠️ **Fa0/4 note:** the running config shows `switchport port-security mac-address sticky` on Fa0/4, but no `switchport port-security` line, and Fa0/4 does not appear in `show port-security`. Port security is **not active** there. Either add `switchport port-security` or remove the line.

---

## 🚀 Possible Improvements

| Idea | Benefit |
|---|---|
| Trigger violations on **Fa0/2** and **Fa0/3** too | Show the counter and the (non-)logging behaviour for restrict and protect |
| Set **maximum 1** on every user port | Strict one-device-per-port policy |
| Enable **errdisable recovery** | Ports recover without manual work |
| Add **BPDU Guard** and **PortFast** | Protect spanning tree on access ports |
| Add **DHCP Snooping** and **Dynamic ARP Inspection** | Layer 2 defence beyond MAC filtering |
| Shut down all unused ports | Smaller attack surface |

---

## 📁 Files in this Repository

| File | Description |
|---|---|
| `Port-security-1.pkt` | Packet Tracer lab file |
| `topology.png` | Topology with the configuration boxes |
| `01-summary-and-fa01.png` | `show port-security` and Fa0/1 details |
| `02-fa03-and-fa02.png` | Fa0/3 and Fa0/2 details |
| `03-fa02-and-fa01.png` | Fa0/2 and Fa0/1 details |
| `04-running-config.png` | Interface configuration on `Switch0` |
| `README.md` | This documentation |

---

## 📸 Screenshots

**Summary and fa01**

![Summary and fa01](01-summary-and-fa01.png)

**Fa03 and fa02**

![Fa03 and fa02](02-fa03-and-fa02.png)

**Fa02 and fa01**

![Fa02 and fa01](03-fa02-and-fa01.png)

**Running config**

![Running config](04-running-config.png)

---

## 👤 Author

<div align="center">

**Maaz Khan**
CCNA-Certified Network & NOC Engineer

![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)

⭐ If this lab helped you, please star the repository!

</div>
