# Deploying an Azure Linux Virtual Machine with SSH Key Authentication

## Objective

Deploy an Ubuntu 24.04 LTS virtual machine in Azure with SSH public key authentication and connect to it with PuTTY using the private key.

## Resources Created

- Virtual machine `MyVM`, Standard B2s, Ubuntu Server 24.04 LTS, in East US
- Public IP address `MyVM-ip` at `104.45.203.84`
- Virtual network `MyVM-vnet` with the `default` subnet
- Network security group `MyVM-nsg` with inbound SSH on port 22 allowed
- Network interface `myvm689`
- SSH key resource `MyVM_key`
- Managed OS disk for `MyVM`

## Implementation

### 1. Deploy the virtual machine

Deployed `MyVM` in East US with an automatically generated SSH key pair and password authentication disabled.

![Linux virtual machine](images/01-linux-virtual-machine.png)

### 2. Review the deployed resources

Reviewed the resource group to confirm the virtual machine, public IP address, network security group, virtual network, network interface, SSH key, and OS disk.

![Resource group resources](images/02-resource-group-resources.png)

## Validation

Configured PuTTY for SSH to the public IP address on port 22 and loaded the private key under Connection, SSH, Auth, Credentials. The session opened an authenticated shell prompt on `MyVM`, confirming SSH key authentication and network access to the virtual machine.

![Connect via PuTTY SSH](images/03-connect-via-putty-ssh.png)

## Key Learnings

- Deploying an Ubuntu virtual machine with SSH key authentication
- Network security group rules for inbound SSH
- Connecting with PuTTY and a private key file
