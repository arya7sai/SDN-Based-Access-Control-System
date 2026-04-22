# SDN-Based Access Control System

## Problem Statement

In traditional networks, access control is enforced using static hardware-based firewalls which are difficult to manage and scale. This project implements a **Software Defined Networking (SDN) based Access Control System** using Mininet and the POX controller. The controller dynamically enforces a MAC address whitelist — only authorized hosts (h1 and h2) are allowed to communicate, while unauthorized hosts (h3) are silently blocked by the controller via OpenFlow flow rules.

---

## Tools & Technologies

- **Mininet** — Network emulation and topology creation
- **POX Controller** — SDN controller (OpenFlow)
- **OpenFlow Protocol** — Match-action flow rule installation
- **iperf** — Network throughput testing
- **ping** — Connectivity testing
- **ovs-ofctl** — Flow table inspection

---

## Topology

```
    h1 (00:00:00:00:00:01)  ─┐
    h2 (00:00:00:00:00:02)  ──── s1 ──── POX Controller
    h3 (00:00:00:00:00:03)  ─┘
```

- 1 switch (s1), 3 hosts (h1, h2, h3)
- h1 and h2 are whitelisted (authorized)
- h3 is not whitelisted (unauthorized/blocked)

---

## Installation & Setup

### 1. Update system
```bash
sudo apt update && sudo apt upgrade -y
```

### 2. Install Mininet and iperf
```bash
sudo apt install -y mininet iperf net-tools
```

### 3. Install POX Controller
```bash
cd ~
git clone https://github.com/noxrepo/pox.git
```

### 4. Clone this repository
```bash
git clone https://github.com/<your-username>/SDN-Based-Access-Control-System.git
cd SDN-Based-Access-Control-System
```

### 5. Copy controller to POX directory
```bash
cp access_control.py ~/pox/pox/
```

---

## Execution Steps

> **Important:** POX controller must be started BEFORE Mininet.

### Terminal 1 — Start POX Controller
```bash
cd ~/pox
./pox.py access_control
```
Expected output:
```
SDN Access Control Started
```

### Terminal 2 — Start Mininet Topology
```bash
sudo mn --topo single,3 --mac --controller=remote
```
> The `--mac` flag assigns simple sequential MACs to hosts so the whitelist matches correctly.

---

## SDN Logic & Flow Rule Design

The controller listens for `PacketIn` events. When a packet arrives at the switch:

1. The source MAC address is extracted from the packet.
2. It is checked against the **ALLOWED_MACS whitelist**.
3. If the MAC is whitelisted → a flow rule (`ofp_flow_mod`) is installed with `OFPP_FLOOD` action, allowing the traffic.
4. If the MAC is not whitelisted → no rule is installed and the packet is dropped silently.

```python
ALLOWED_MACS = [
    "00:00:00:00:00:01",  # h1
    "00:00:00:00:00:02"   # h2
]
```

---

## Testing & Demonstration

Run the following commands inside the Mininet CLI:

### Start iperf server on h1
```
mininet> h1 iperf -s &
```

### Scenario 1: Allowed vs Blocked (ping)
```
mininet> h1 ping -c 3 h2      # Expected: SUCCESS (0% packet loss)
mininet> h3 ping -c 3 h1      # Expected: FAIL (100% packet loss)
```

### Scenario 2: Normal vs Failure (iperf throughput)
```
mininet> h2 iperf -c 10.0.0.1     # Expected: HIGH throughput (Gbits/sec)
mininet> h3 iperf -c 10.0.0.1     # Expected: FAIL (No route to host)
```

### Flow Table Verification
```bash
sudo ovs-ofctl dump-flows s1
```
Only h1 and h2's MAC addresses should appear in the flow table. h3 will have no entry.

---

## Expected Output

| Test | Host | Result |
|------|------|--------|
| ping | h1 → h2 | 0% packet loss ✅ |
| ping | h3 → h1 | 100% packet loss, Destination Host Unreachable ❌ |
| iperf | h2 → h1 | ~30 Gbits/sec throughput ✅ |
| iperf | h3 → h1 | tcp connect failed: No route to host ❌ |

POX controller terminal will show:
```
[ALLOWED] 00:00:00:00:00:01
[ALLOWED] 00:00:00:00:00:02
[BLOCKED] 00:00:00:00:00:03
```

---

## Validation & Regression Testing

- **Ping validation**: Verifies layer 3 reachability between hosts
- **iperf validation**: Verifies actual TCP throughput for allowed hosts and connection failure for blocked hosts
- **Flow table inspection**: `ovs-ofctl dump-flows s1` confirms only whitelisted MACs have installed flow rules
- **Regression**: Modifying the `ALLOWED_MACS` list and restarting the controller updates access control behavior without breaking valid existing rules

---

## Project Structure

```
SDN-Based-Access-Control-System/
├── access_control.py      # POX controller with whitelist logic
├── README.md              # This file
└── screenshots/           # Proof of execution
    ├── ping_allowed.png
    ├── ping_blocked.png
    ├── iperf_allowed.png
    ├── iperf_blocked.png
    └── flow_table.png
```

---

## Proof of Execution

Screenshots are available in the `/screenshots` folder:
- Ping results (allowed and blocked)
- iperf results (allowed and blocked)
- Flow table output from `ovs-ofctl dump-flows s1`

---

## References

- [Mininet Official Documentation](https://mininet.org/overview/)
- [Mininet Walkthrough](https://mininet.org/walkthrough/)
- [POX Controller Wiki](https://noxrepo.github.io/pox-doc/html/)
- [OpenFlow Specification](https://opennetworking.org/wp-content/uploads/2013/04/openflow-spec-v1.0.0.pdf)
- [Mininet GitHub](https://github.com/mininet/mininet)
