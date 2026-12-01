# DNSWatch – DNS Resolution and Website Connectivity Simulator

**Course:** Computer Networks (BCS502) — Visvesvaraya Technological University (VTU)  
**Institution:** Government Engineering College, Hassan — Department of Computer Science & Engineering  
**Team:** Milana (`4GH24CS073`), Sinchana H S (`4GH24CS109`), Yashasvitha K S (`4GH24CS125`)  
**Guide:** Prof. Kiran M P, Dept. of CSE

## Overview

DNSWatch is a full-stack web application that combines real DNS lookups with an interactive 5-stage educational visualization of the DNS resolution hierarchy, safe simulated DNS failure scenarios, separate TCP/HTTP website connectivity probing, and persistent SQLite lookup history.

## Implemented Modules

1. **User Interface Module (`src/App.jsx`)** — Modern React.js dashboard with domain input, quick-test chips, simulation mode selector, and navigation tabs.
2. **DNS Query Module (`server/dnsService.js`)** — Uses Node.js `dns.promises` to resolve `A`, `AAAA`, `MX`, `NS`, `CNAME`, and `TXT` records and measure resolution latency.
3. **DNS Resolution Simulation Module (`server/simulationService.js`, `src/components/DnsFlowSimulator.jsx`)** — Interactive animated SVG diagram walking through Client → Recursive Resolver → Root Server (`.`) → TLD Server → Authoritative Name Server.
4. **DNS Record Display Module (`src/components/DnsRecordsPanel.jsx`)** — Structured display of IPv4, IPv6, MX, NS, CNAME, and TXT records with TTLs and copy-to-clipboard support.
5. **Failure Simulation Module (`server/simulationService.js`)** — Safe, non-disruptive simulations for `NXDOMAIN`, `SERVFAIL`, `DNS Timeout`, and `DNS OK / Website Unreachable`.
6. **Website Connectivity Module (`server/connectivityService.js`, `src/components/ConnectivityCard.jsx`)** — Independently tests TCP reachability (port 443/80) and HTTP/HTTPS response status to distinguish DNS resolution from server availability.
7. **History & Report Module (`server/db.js`, `src/components/HistoryPanel.jsx`)** — Uses Node.js built-in SQLite (`node:sqlite`) to persist lookup history, render a latency comparison chart, and export JSON diagnostic reports.
8. **Cisco Packet Tracer Lab (`src/components/PacketTracerLab.jsx`, `packet-tracer/`)** — Interactive 2-subnet Packet Tracer topology & PDU simulation mode (`Capture / Forward`, Event List, Layer 2–7 OSI inspector, IP addressing table, and downloadable `Router0` Cisco IOS CLI config).

## Running Locally

```bash
# 1. Install dependencies
npm.cmd install

# 2. Run both Express API (port 3001) and Vite React frontend (port 5173)
npm.cmd run dev
```

Or build the frontend and run the unified production server on port `3001`:

```bash
npm.cmd run build
npm.cmd start
```

