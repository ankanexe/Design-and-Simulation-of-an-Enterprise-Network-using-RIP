# Design and Simulation of an Enterprise Network using RIP

**Course:** Computer Networks Lab (`BTS59116`)  
**University:** Brainware University — Department of Computer Science & Engineering  
**Programme:** B.Tech. (Computer Science & Engineering), Semester V (2026–2027)  
**Tool:** Cisco Packet Tracer (RIPv2)

---

## Team Details

| Sl. No. | Student Name | Student Code | Role |
|:---:|:---|:---|:---|
| 1 | **Mainak Mridha** | `BWU/BTS/24/386` | **Team Leader** |
| 2 | Lalita Kumari | `BWU/BTS/24/665` | Team Member |
| 3 | Sathi Ray | `BWU/BTS/24/668` | Team Member |
| 4 | Ankan Halder | `BWU/BTS/24/381` | Team Member |
| 5 | Rajendra Giri | `BWU/BTS/24/696` | Team Member |

---

## Project Overview

This project implements and documents an enterprise network connecting three departmental LANs (`192.168.1.0/24`, `192.168.2.0/24`, `192.168.3.0/24`) through three Cisco `Router-PT` routers (`Router0`, `Router1`, `Router2`) arranged in a redundant triangle over Serial WAN links (`10.0.1.0/24`, `10.0.2.0/24`, `10.0.3.0/24`) using **Routing Information Protocol Version 2 (RIPv2)**.

### Repository Structure

```text
Design and Simulation of an Enterprise Network using RIP/
├── Packet_Tracer/
│   └── Enterprise_RIP_Network.pkt       # Cisco Packet Tracer simulation file
├── Documentation/
│   ├── Project_Report.pdf               # Final formatted PDF report
│   └── README.md                        # Documentation guide
├── Configurations/
│   ├── Router0_Configuration.txt        # Improved Cisco IOS RIPv2 config for Router0
│   ├── Router1_Configuration.txt        # Improved Cisco IOS RIPv2 config for Router1
│   └── Router2_Configuration.txt        # Improved Cisco IOS RIPv2 config for Router2
├── Screenshots/
│   ├── topology.png                     # Packet Tracer topology capture
│   ├── ip-route.png                     # Router0 show ip route rip capture
│   └── ping.png                         # PC1 -> PC3 ping capture
├── LICENSE
├── README.md
└── .gitignore
```

---

## Improvements Made Over the Base Repository

1. **Added `passive-interface fastethernet 0/0`** on all three routers in `Configurations/` so RIPv2 multicast updates (`224.0.0.9`) are not broadcast unnecessarily into end-user LAN switches.
2. **Added `no ip domain-lookup` and descriptive interface labels** to every router configuration.
3. **Audited existing Packet Tracer evidence honestly:** Identified that `Screenshots/ip-route.png` from the base repository shows `10.0.2.0` and `192.168.2.0/24` on `Router0` (missing `192.168.3.0/24`), and documented the exact verification procedure to re-verify full convergence (`192.168.2.0/24` and `192.168.3.0/24`) and link-failure failover inside Cisco Packet Tracer.

---

## How to Open and Run in Cisco Packet Tracer

1. Install **Cisco Packet Tracer** (v9.0.1 or compatible, available via Cisco Networking Academy at `netacad.com`).
2. Open `Packet_Tracer/Enterprise_RIP_Network.pkt`.
3. *(Recommended)* Apply the improved configurations from `Configurations/Router0_Configuration.txt` through `Router2_Configuration.txt` in each router's **CLI** tab (to add `passive-interface fastethernet 0/0` and verify all interfaces are `up / up` and converged).
4. Verify routing tables on each router:
   ```ios
   show ip interface brief
   show ip route
   show ip protocols
   ```
5. Open **PC1 → Desktop → Command Prompt** and run cross-LAN connectivity tests:
   ```cmd
   ping 192.168.1.1
   ping 192.168.2.10
   ping 192.168.3.10
   tracert 192.168.3.10
   ```

---

## Attribution

Based on the open-source MIT-licensed repository [abhikpaul1/rip-enterprise-network](https://github.com/abhikpaul1/rip-enterprise-network), adapted, audited, improved, and documented for **Brainware University — Computer Networks Lab (BTS59116)**.
