# Defense in Depth | Network security lab

**NTI Network Security · August–September 2025 · Cisco Packet Tracer**

I built a simulated network with an internal LAN, a DMZ, remote sites and centralized services. My goal was to control traffic between zones and keep administrative activity traceable.

![Topology showing the DMZ, inside networks, AAA and VPN endpoints](images/defense.jpg)

## How the layers work together

| Layer | Lab implementation | Purpose |
| --- | --- | --- |
| Network boundaries | Zone-based firewall and ACLs | Separate the public-facing web server from internal hosts |
| Administration | SSH, TACACS+ and RADIUS | Centralize authentication and restrict management access |
| Connectivity | VPN endpoints | Protect traffic between sites |
| Operations | Syslog, NTP and SNMP | Collect events, align clocks and monitor devices |

## Review the design

Follow the web server in the DMZ, the inside switch and the AAA servers in the diagram. They sit on separate segments. A web service connection and a device management session therefore require separate policy decisions.

[Review checklist](docs/review.md) · The diagram documents the simulated architecture. Device credentials, shared keys and raw configuration files are excluded.

---

**Abdelrahman Waleed** · [Portfolio](https://abdelrahman-waleed17-portfolio.abdelwahab-k-9684.chatgpt.site) · [LinkedIn](https://www.linkedin.com/in/abdelrahmanwaleed17/)
