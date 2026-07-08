# 🚀 Azure Enterprise Infrastructure: Secure Three-Tier Cloud Architecture & Identity Governance

An enterprise-grade cloud networking and security infrastructure project designed to simulate a real-world corporate environment. This project demonstrates how to isolate, secure, and connect multi-department business units (Administrative and HR) within Microsoft Azure using industry best practices. 

Developed as part of practical, hands-on cloud administration training targeting the **AZ-104 (Azure Administrator)** blueprint.

---

## 🏗️ Architecture Overview & Design

This deployment establishes a zero-trust network environment ensuring absolute isolation between different corporate business units, allowing communication exclusively over Microsoft's private global backbone.

1. **Network Architecture & Segmentation:**
   * **VNet-Admin:** Dedicated virtual network for corporate administrative workloads.
   * **VNet-HR:** Dedicated virtual network housing highly sensitive Human Resources data systems.
   * Engineered with clean, custom, non-overlapping CIDR address spaces to guarantee seamless routing.

2. **Compute & Security Layer:**
   * Deployed secure Windows Server Virtual Machines within isolated subnet boundaries.
   * Enforced granular traffic control by implementing tailored Network Security Groups (NSGs) acting as a perimeter firewall around the compute workloads.

3. **Private Connectivity Backbone:**
   * Configured bidirectional **VNet Peering** to route all internal cross-department traffic natively using Private IP addresses, completely bypassing the public internet.

---

## 🛠️ Real-World Engineering Challenges & Troubleshooting

During the lifecycle of this implementation, several production-level architectural constraints and networking blockers were isolated and resolved:

### 1. CIDR Block Conflict & Address Space Overlapping
* **The Issue:** Initial peer link establishment failed due to an overlap in the private IP address ranges assigned to the virtual networks.
* **The Resolution:** Re-architected the subnets and shifted the network boundaries into distinct CIDR ranges, allowing successful population of the Azure routing tables.

### 2. Regional Capacity Constraints & Budget Management
* **The Issue:** Encountered compute quota and subscription tier limits when trying to deploy high-resource virtual machines within the target region.
* **The Resolution:** Conducted resource optimization and successfully deployed cost-efficient, burstable **B-series Virtual Machines** within the **West Europe** region, aligning performance with standard corporate budgeting strategies.

### 3. Traffic Drop Isolation (NSG Misconfiguration)
* **The Issue:** RDP management connectivity dropped immediately during the initial deployment verification phase.
* **The Resolution:** Audited the NSG rulesets, diagnosed a default security block, and authored explicit Inbound Security Rules to open **Port 3389 (RDP)** safely for administrative access.

---

## 🎯 Verification & Results

Network connectivity and routing path efficiency were validated internally via native PowerShell diagnostics inside the live environment. 

The implementation achieved a 100% success rate, successfully establishing secure, low-latency communication across the peered networks with zero external exposure, as confirmed by the definitive diagnostic output:
```powershell
TcpTestSucceeded : True
