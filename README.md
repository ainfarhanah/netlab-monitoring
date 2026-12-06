# Hybrid Monitoring & AI-Agent VM Benchmark Lab: Zabbix 8.0 + ZeroTier + MikroTik + Hermes Agent

An infrastructure monitoring and AI-Ops lab built on **Proxmox VE** using **Zabbix 8.0 LTS**, **ZeroTier**, **MikroTik RouterOS 7**, and **Hermes Agent** (via MCP) to monitor on-premises networking and **compare real-world usage, performance, and reliability across two AI-agent cloud VM providers: [`bruny.dev`](https://bruny.dev) and [`BoxCompute`](https://boxcompute.ai)**


## Architecture
```mermaid
flowchart LR
    subgraph PVE["Proxmox VE Hypervisor"]
        subgraph HERMES["zt-hermes (AI Control Plane)"]
            H["Hermes Agent (Claude)"]
            ZMCP["Zabbix MCP Server (stdio)"]
            H --> ZMCP
        end

        subgraph ZBX["zabbix-lab (Ubuntu 24.04)"]
            ZS["Zabbix 8.0 LTS + PostgreSQL + Nginx"]
            ZT1["ZeroTier"]
        end

        ZMCP -- "LAN JSON-RPC API (:8080)" --> ZS
    end

    subgraph REMOTE["Remote Site (On-Prem)"]
        ZT2["ZeroTier (zerotier1)"]
        MT["MikroTik RB5009 (RouterOS 7)"]
        ZT2 --- MT
    end

    subgraph CLOUD["AI Agent VM Providers (Compared in Zabbix)"]
        BR["bruny.dev VM (KL / SGP)"]
        BC["BoxCompute VM (Cyberjaya, MY)"]
    end

    ZT1 <-- "Encrypted ZeroTier Overlay (SNMPv2 UDP/161)" --> ZT2
    BR -- "Zabbix Agent 2 Active / ZeroTier (:10051)" --> ZS
    BC -- "Zabbix Agent 2 Active / ZeroTier (:10051)" --> ZS
    H -. "Optional BoxCompute MCP (OAuth)" .-> BC
```
