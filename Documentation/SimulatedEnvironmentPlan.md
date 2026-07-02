# Constraints 

- The simulated enterprise environment will be hosted on a single physical laptop. Which means resources are limited.

# Hardware

- AlienWare Gaming Laptop Setup
    CPU
    - Intel Core 7 Series 2 240H 10 cores / 16 threads

    Memory
    - 32GB NVIDIA GeForce RTX 5060
    - Approximately 20 GB available for virtual machines

    Storage
    - 1 TB SSD
    - Approximately 650 GB available

    Hypervisor
    - VMware Workstation

# Design Goals

- Simulate a realistic enterprise environment
- Support detection engineering development
- Support attack simulation and validation
- Support centralized logging
- Support automated workflows

# Requirements

Enterprise at a minimum needs to provide the following.

- Centralized logging
- Active Directory
- Endpoint telemtry
- Firewall
- Vulnerability Scanning
- Attack Simulation

# Potential Tools

Wazuh - is an open source SIEM/XDR platform that can provide both centrailized logging and vulnerability scanning. The official documentation recommends:
    - 50 GB of storage
    - 4 vCPU
    - 8 GiB of RAM

This is within the available resources.

Source: https://documentation.wazuh.com/current/quickstart.html


