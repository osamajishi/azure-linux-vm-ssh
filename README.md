# Azure Linux Virtual Machine Deployment & SSH Authentication

This project documents the deployment of an Ubuntu 24.04 LTS Virtual Machine in Microsoft Azure and establishing a secure remote SSH session using PuTTY with an SSH private key.

---

## Overview
* **Virtual Machine Name:** MyVM
* **Operating System:** Ubuntu Server 24.04 LTS
* **Size:** Standard_B2s (2 vCPUs, 4 GiB memory)
* **Authentication Method:** SSH Public Key
* **Username:** linuxuser
* **Public IP:** 104.45.203.84
* **Security Rule:** Inbound SSH (Port 22) allowed via Network Security Group

---

## 1. Virtual Machine Provisioning
The virtual machine was deployed in the `East US` region within a dedicated virtual network (`MyVM-vnet`) and network interface (`myvm689`). The SSH key pair was automatically generated during provisioning, and password authentication was disabled for security.

![Azure Linux VM Overview](linux-vm.png)

---

## 2. Verified Deployed Resources
All provisioned resources in resource group `lab-331-2297488-ab867045`:
* **Virtual Machine:** `MyVM`
* **Public IP Address:** `MyVM-ip`
* **Network Security Group:** `MyVM-nsg`
* **Virtual Network:** `MyVM-vnet`
* **Network Interface:** `myvm689`
* **SSH Key Resource:** `MyVM_key`
* **Managed OS Disk:** `MyVM_OsDisk_1_8fdbcc533ed54f8885b3804ba9b394cc`

![Resource Group Resources](resource-group-resources.png)

---

## 3. Connecting via PuTTY Using SSH Private Key
1. Converted the Azure-generated private key (`.pem`) into PuTTY format (`.ppk`) using PuTTYgen (if needed).
2. Opened PuTTY and configured the connection:
   * **Host Name (or IP address):** `linuxuser@104.45.203.84`
   * **Port:** `22`
   * **Connection type:** `SSH`
3. Navigated to **Connection > SSH > Auth > Credentials** and loaded the private key file (`.ppk`).
4. Connected to the session, accepted the host key signature, and gained shell access as `linuxuser@MyVM`.

![PuTTY SSH Terminal Session](putty-connection-use-privatekeyssh.png)

---

## 4. Deployment Artifacts
* The exported Azure Resource Manager (ARM) template defining the VM, VNet, Subnet, NSG, and NIC is stored in `template_2.json`.
