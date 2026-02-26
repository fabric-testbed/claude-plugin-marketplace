# FABRIC Testbed Development Guide

A comprehensive reference for building experiments on the [FABRIC](https://fabric-testbed.net/) distributed network research testbed using FABlib, the official Python client library.

## Core Concepts

FABRIC is a nationwide research infrastructure providing programmable networking, compute, and storage resources. Experiments are organized as **slices** containing **nodes** (VMs), **network services** (L2/L3 connectivity), **interfaces** (network ports), and **components** (GPUs, SmartNICs, FPGAs, NVMe).

| Concept | Purpose |
|---------|---------|
| **FablibManager** | Main entry point; manages slices, configuration, SSH keys, tokens, and resource queries |
| **Slice** | An experiment container holding nodes, networks, and interfaces |
| **Node** | A virtual machine running on a FABRIC site |
| **NetworkService** | L2 or L3 network connecting nodes across sites |
| **Interface** | A network port on a node, attached to a network service |
| **Component** | Hardware accelerator (GPU, FPGA, SmartNIC) or storage (NVMe) attached to a node |

## Project Structure

```
my-fabric-experiment/
├── notebook.ipynb           # Jupyter notebook for interactive experiments
├── script.py                # Standalone Python script
└── requirements.txt         # fabrictestbed-extensions + any extras
```

## Getting Started

### Import and Initialization

```python
from fabrictestbed_extensions.fablib.fablib import FablibManager

fablib = FablibManager()
```

FablibManager reads configuration from environment variables or a configuration file (`fabric_rc`). Key environment variables:

| Variable | Purpose |
|----------|---------|
| `FABRIC_CREDMGR_HOST` | Credential manager URL |
| `FABRIC_ORCHESTRATOR_HOST` | Orchestrator URL |
| `FABRIC_TOKEN_LOCATION` | Path to token file |
| `FABRIC_BASTION_HOST` | SSH bastion host |
| `FABRIC_BASTION_USERNAME` | SSH bastion username |
| `FABRIC_BASTION_KEY_LOCATION` | Path to bastion SSH private key |
| `FABRIC_SLICE_PRIVATE_KEY_FILE` | Path to slice SSH private key |
| `FABRIC_SLICE_PUBLIC_KEY_FILE` | Path to slice SSH public key |

### Verify Configuration

```python
fablib.show_config()

# Validate and auto-configure (creates SSH keys if missing, etc.)
fablib.verify_and_configure()

# Save current configuration
fablib.save_config()
```

## FablibManager API Reference

### Slice Management

```python
# Create a new slice
slice = fablib.new_slice(name="my-experiment")

# Get an existing slice by name or ID
slice = fablib.get_slice(name="my-experiment")
slice = fablib.get_slice(slice_id="abc-123-def")

# List all slices
# Returns a table; use output="pandas" for DataFrame
fablib.list_slices(
    excludes=None,          # List of slice states to exclude
    output=None,            # None (print), "text", "pandas", "json", "list"
    fields=None,            # List of fields to include
    quiet=False,            # If True, suppress printed output
    filter_function=None,   # Callable filter
    pretty_names=True       # Use human-readable column names
)

# Delete all slices
fablib.delete_all(progress=True)
```

### Site Discovery

```python
# List all sites and their available resources
fablib.list_sites(
    output=None,            # None (print), "text", "pandas", "json", "list"
    fields=None,            # List of fields to include
    quiet=False,
    filter_function=None,   # Callable filter on site properties
    pretty_names=True,
    start=None,             # Start time for resource availability window
    end=None                # End time for resource availability window
)

# List all hosts
fablib.list_hosts(
    output=None,
    fields=None,
    quiet=False,
    filter_function=None
)

# Get a random site (useful for quick experiments)
site = fablib.get_random_site(
    avoid=None,             # List of site names to avoid
    filter_function=None,   # Callable filter
    update=True             # Refresh site data before selecting
)

# Get multiple random sites
sites = fablib.get_random_sites(
    count=1,
    avoid=None,
    filter_function=None,
    update=True
)
```

### Image Discovery

```python
# Get dictionary of available VM images
images = fablib.get_image_names()
```

### FABnet Subnet Constants

```python
from ipaddress import IPv4Network, IPv6Network

# Used for routing with FABnet L3 networks
fablib.FABNETV4_SUBNET      # IPv4Network("10.128.0.0/10")
fablib.FABNETV6_SUBNET      # IPv6 equivalent
fablib.FABNETV4EXT_SUBNET   # External IPv4 subnet
```

## Slice API Reference

### Creating and Managing Slices

```python
slice = fablib.new_slice(name="my-experiment")

# After adding nodes and networks, submit the slice
slice.submit(
    wait=True,              # Block until slice is ready
    wait_timeout=1800,      # Timeout in seconds (default 30 min)
    wait_interval=20,       # Polling interval in seconds
    progress=True,          # Show progress bar
    post_boot_config=True,  # Run post-boot configuration (IP setup, etc.)
    wait_ssh=True,          # Wait for SSH to become available
    extra_ssh_keys=None,    # Additional SSH public keys to inject
    lease_start_time=None   # Schedule future start time
)

# Modify an existing slice (add/remove resources)
slice.modify(
    wait=True,
    wait_timeout=600
)
slice.modify_accept()

# Renew a slice lease
slice.renew(end_date=None, days=None)

# Delete a slice
slice.delete()
```

### Querying Slice State

```python
# Display slice information
slice.show()

# Get slice ID
slice_id = slice.get_slice_id()

# Update slice state from the server
slice.update()

# Validate slice topology before submit
slice.validate()

# List resources
slice.list_nodes()
slice.list_networks()
slice.list_interfaces()
```

### Adding Nodes

```python
node = slice.add_node(
    name="node1",
    site=None,              # Site name (e.g., "TACC", "STAR", "MAX")
    cores=2,                # Number of CPU cores
    ram=8,                  # RAM in GB
    disk=10,                # Disk in GB
    image=None,             # OS image name (see Common Images below)
    instance_type=None,     # Instance type override
    host=None,              # Specific host within site
    validate=False,         # Validate node before adding
    raise_exception=False   # Raise on validation failure
)
```

### Adding L2 Networks

```python
net = slice.add_l2network(
    name=None,              # Network name
    interfaces=[],          # List of Interface objects to connect
    type=None,              # "L2Bridge", "L2PTP", or "L2STS"
    subnet=None,            # IPv4Network or IPv6Network for auto-config
    gateway=None            # Gateway IP for the subnet
)
```

**L2 Network Types:**

| Type | Purpose | Interfaces |
|------|---------|------------|
| `L2Bridge` | Layer 2 bridge within a single site | 2+ on same site |
| `L2PTP` | Point-to-point across sites | Exactly 2 |
| `L2STS` | Site-to-site VLAN | 2+ across sites |

### Adding L3 Networks

```python
net = slice.add_l3network(
    name=None,              # Network name
    interfaces=[],          # List of Interface objects to connect
    type="IPv4",            # "IPv4", "IPv6", "IPv4Ext", "IPv6Ext"
    technology=None,        # Network technology
    subnet=None,            # Override subnet
    site=None               # Site for the network service
)
```

**L3 Network Types:**

| Type | Purpose |
|------|---------|
| `IPv4` | FABnet IPv4 — private L3 connectivity across FABRIC sites |
| `IPv6` | FABnet IPv6 — private L3 connectivity across FABRIC sites |
| `IPv4Ext` | FABnet IPv4 with external (internet) connectivity |
| `IPv6Ext` | FABnet IPv6 with external (internet) connectivity |

### SSH Operations

```python
# Wait for SSH to become available on all nodes
slice.wait_ssh(timeout=1800, interval=20, progress=False)

# Test SSH connectivity to all nodes
slice.test_ssh()

# Run post-boot configuration (IP assignment, etc.)
slice.post_boot_config()
```

### Accessing Nodes

```python
# Get a specific node by name
node = slice.get_node("node1")

# Get all nodes
nodes = slice.get_nodes()
```

## Node API Reference

### Adding Components

```python
# Add a hardware component (GPU, SmartNIC, FPGA, NVMe)
component = node.add_component(
    model=None,             # Component model constant (see below)
    name=None               # Component name
)

# Add persistent storage volume
component = node.add_storage(
    name="my-volume",       # Volume name
    auto_mount=False        # Auto-mount the volume
)

# Convenience method: add FABnet interface + network in one call
node.add_fabnet(
    name="FABNET",
    net_type="IPv4",        # "IPv4" or "IPv6"
    nic_type="NIC_Basic",   # NIC model
    routes=None,            # Custom routes
    subnet=None             # Custom subnet
)
```

### Command Execution

```python
# Execute a command on the node via SSH
stdout, stderr = node.execute(
    command="hostname",
    retry=3,                # Number of retries on failure
    retry_interval=10,      # Seconds between retries
    quiet=False,            # Suppress output
    output_file=None        # Write output to file
)

# File transfer
node.upload_file(
    local_path="/path/to/local/file",
    remote_path=".",        # Remote destination
    retry=3
)

node.download_file(
    local_path="/path/to/local/destination",
    remote_path="/path/on/node",
    retry=3
)
```

### Network Configuration

```python
# Add an IP address to an interface
node.ip_addr_add(
    addr="10.0.0.1",       # IP address
    subnet="10.0.0.0/24",  # Subnet in CIDR notation
    interface="eth1",       # Interface name
    persistent=None         # Make persistent across reboots
)

# Bring an interface up
node.ip_link_up(
    subnet="10.0.0.0/24",
    interface="eth1"
)

# Add a route
node.ip_route_add(
    subnet="10.128.0.0/10", # Destination subnet
    gateway="10.0.0.1",     # Next hop gateway
    interface=None,          # Optional interface
    persistent=None          # Persist across reboots
)

# High-level route helper
node.add_route(
    subnet="10.128.0.0/10",
    next_hop="10.0.0.1"
)
```

### Node Information

```python
# Get SSH command string for manual connection
ssh_cmd = node.get_ssh_command()

# Get management IP address
mgmt_ip = node.get_management_ip()

# Get the site this node is on
site = node.get_site()

# Get node name
name = node.get_name()

# Get interfaces
iface = node.get_interface(network_name="my-network")
ifaces = node.get_interfaces()

# Get storage component
storage = node.get_storage(name="my-volume")
```

## NetworkService API Reference

```python
# Add an interface to an existing network
net.add_interface(interface)

# Get all interfaces on this network
interfaces = net.get_interfaces()

# Get the gateway IP (for L3 networks)
gateway = net.get_gateway()
```

## Interface API Reference

```python
# Set interface configuration mode
iface.set_mode(mode)    # "auto", "manual", or "config"

# Get IP address assigned to this interface
ip = iface.get_ip_addr()

# Get the OS-level interface name (e.g., "eth1", "ens7")
os_iface = iface.get_os_interface()

# Get MAC address
mac = iface.get_mac()

# Add a sub-interface (VLAN tagging)
sub_iface = iface.add_sub_interface(
    name="vlan100",
    vlan=100,
    bw=10               # Bandwidth in Gbps
)
```

## Component API Reference

```python
# Get interfaces on this component
interfaces = component.get_interfaces()

# Get the device name (e.g., /dev/nvme0n1)
device = component.get_device_name()

# Configure NVMe storage (partition, format, mount)
component.configure_nvme(
    mount_point=""       # Mount point path
)
```

## Component Model Constants

Use these string constants with `node.add_component(model=...)`:

### NICs

| Constant | Description |
|----------|-------------|
| `NIC_Basic` | Basic virtual NIC (shared, 1 per node) |
| `NIC_ConnectX_5` | Mellanox ConnectX-5 25G SmartNIC |
| `NIC_ConnectX_6` | Mellanox ConnectX-6 25/100G SmartNIC |
| `NIC_ConnectX_7_100` | NVIDIA ConnectX-7 100G SmartNIC |
| `NIC_ConnectX_7_400` | NVIDIA ConnectX-7 400G SmartNIC |
| `NIC_BlueField_2_ConnectX_6` | NVIDIA BlueField-2 DPU with ConnectX-6 |
| `NIC_ConnectX_7_100` | NVIDIA BlueField-3 DPU 100G (2 ports) |
| `NIC_ConnectX_7_400` | NVIDIA BlueField-3 DPU 400G (2 ports) |

### GPUs

| Constant | Description |
|----------|-------------|
| `GPU_TeslaT4` | NVIDIA Tesla T4 (inference, 16 GB) |
| `GPU_RTX6000` | NVIDIA RTX 6000 (rendering, 24 GB) |
| `GPU_A30` | NVIDIA A30 (mixed precision, 24 GB) |
| `GPU_A40` | NVIDIA A40 (visualization + compute, 48 GB) |

### Storage

| Constant | Description |
|----------|-------------|
| `NVME_P4510` | Intel P4510 NVMe SSD |

### FPGAs

| Constant | Description |
|----------|-------------|
| `FPGA_Xilinx_U280` | Xilinx Alveo U280 FPGA |
| `FPGA_Xilinx_SN1022` | Xilinx SN1022 Smart FPGA NIC |

## Common VM Images

| Image Name | Description |
|------------|-------------|
| `default_ubuntu_24` | Ubuntu 24.04 LTS |
| `default_ubuntu_22` | Ubuntu 22.04 LTS |
| `default_ubuntu_20` | Ubuntu 20.04 LTS |
| `default_centos_9_stream` | CentOS Stream 9 |
| `default_rocky_9` | Rocky Linux 9 |
| `default_rocky_8` | Rocky Linux 8 |
| `default_debian_12` | Debian 12 (Bookworm) |
| `default_fedora_40` | Fedora 40 |
| `default_kali` | Kali Linux |
| `docker_ubuntu_22` | Ubuntu 22.04 with Docker pre-installed |
| `docker_rocky_8` | Rocky Linux 8 with Docker pre-installed |
| `docker_rocky_9` | Rocky Linux 9 with Docker pre-installed |
| `docker_ubuntu_20` | Ubuntu 20.04 with Docker pre-installed |
| `dpu_ubuntu_24` | Ubuntu 24.04 for BlueField DPU hosts |

## Filter Functions

Filter functions are callables that receive a row (dict-like) and return `True` to include or `False` to exclude. Use non-pretty (internal) field names.

### Available Filter Fields for `list_sites`

| Field | Description |
|-------|-------------|
| `cores_available` | Number of available CPU cores |
| `ram_available` | Available RAM in GB |
| `disk_available` | Available disk in GB |
| `nic_basic_available` | Available basic NICs |
| `nic_connectx_5_available` | Available ConnectX-5 NICs |
| `nic_connectx_6_available` | Available ConnectX-6 NICs |
| `nic_connectx_7_100_available` | Available ConnectX-7 100G NICs |
| `nic_connectx_7_400_available` | Available ConnectX-7 400G NICs |
| `nvme_available` | Available NVMe drives |
| `tesla_t4_available` | Available Tesla T4 GPUs |
| `rtx6000_available` | Available RTX 6000 GPUs |
| `a30_available` | Available A30 GPUs |
| `a40_available` | Available A40 GPUs |
| `fpga_u280_available` | Available U280 FPGAs |
| `nic_connectx_7_available` | Available ConnectX-7/BlueField-3 DPUs |
| `name` | Site name |
| `state` | Site operational state |
| `location` | Geographic location |
| `ptp_capable` | Whether site supports PTP time sync |

### Filter Examples

```python
# Sites with available GPUs
fablib.list_sites(
    filter_function=lambda row: row["tesla_t4_available"] > 0
)

# Sites with at least 32 cores and 64 GB RAM
fablib.list_sites(
    filter_function=lambda row: (
        row["cores_available"] >= 32 and
        row["ram_available"] >= 64
    )
)

# Random site with ConnectX-6 SmartNIC
site = fablib.get_random_site(
    filter_function=lambda row: row["nic_connectx_6_available"] > 0
)

# Random site avoiding specific sites
site = fablib.get_random_site(avoid=["STAR", "TACC"])
```

## Common Patterns

### Pattern 1: Basic Single-Node Experiment

The simplest FABRIC experiment: one node on a random site.

```python
from fabrictestbed_extensions.fablib.fablib import FablibManager

fablib = FablibManager()

slice = fablib.new_slice(name="basic-experiment")

node = slice.add_node(
    name="node1",
    site=fablib.get_random_site(),
    cores=4,
    ram=16,
    disk=50,
    image="default_ubuntu_22"
)

slice.submit(wait=True)

# Execute commands
stdout, stderr = node.execute("uname -a")
print(stdout)

# Clean up
slice.delete()
```

### Pattern 2: L2 Point-to-Point Network

Connect two nodes on different sites with a Layer 2 link.

```python
slice = fablib.new_slice(name="l2-ptp")

node1 = slice.add_node(name="node1", site="TACC")
node2 = slice.add_node(name="node2", site="STAR")

# Add NIC components
nic1 = node1.add_component(model="NIC_Basic", name="nic1")
nic2 = node2.add_component(model="NIC_Basic", name="nic2")

# Get interfaces from the NICs
iface1 = nic1.get_interfaces()[0]
iface2 = nic2.get_interfaces()[0]

# Create L2 point-to-point network
net = slice.add_l2network(
    name="ptp-net",
    interfaces=[iface1, iface2],
    type="L2PTP"
)

slice.submit(wait=True)

# Configure IP addresses manually
node1.ip_addr_add(addr="192.168.1.1", subnet="192.168.1.0/24",
                  interface=iface1.get_os_interface())
node1.ip_link_up(subnet="192.168.1.0/24", interface=iface1.get_os_interface())

node2.ip_addr_add(addr="192.168.1.2", subnet="192.168.1.0/24",
                  interface=iface2.get_os_interface())
node2.ip_link_up(subnet="192.168.1.0/24", interface=iface2.get_os_interface())

# Test connectivity
stdout, stderr = node1.execute("ping -c 3 192.168.1.2")
print(stdout)
```

### Pattern 3: Modern L2 Network with Auto Mode

The preferred modern approach: create the network first, then attach interfaces with `set_mode('auto')`.

```python
slice = fablib.new_slice(name="modern-l2")

node1 = slice.add_node(name="node1", site="TACC")
node2 = slice.add_node(name="node2", site="STAR")

nic1 = node1.add_component(model="NIC_Basic", name="nic1")
nic2 = node2.add_component(model="NIC_Basic", name="nic2")

iface1 = nic1.get_interfaces()[0]
iface2 = nic2.get_interfaces()[0]

# Set interfaces to auto mode for automatic IP configuration
iface1.set_mode("auto")
iface2.set_mode("auto")

# Create network and add interfaces
from ipaddress import IPv4Network
net = slice.add_l2network(
    name="auto-net",
    type="L2PTP",
    subnet=IPv4Network("192.168.1.0/24")
)
net.add_interface(iface1)
net.add_interface(iface2)

slice.submit(wait=True)
# IPs are automatically assigned and configured
```

### Pattern 4: FABnet L3 Network (Manual Setup)

Create an L3 FABnet network for multi-site IP connectivity with routing.

```python
slice = fablib.new_slice(name="fabnet-l3")

node1 = slice.add_node(name="node1", site="TACC")
node2 = slice.add_node(name="node2", site="STAR")

nic1 = node1.add_component(model="NIC_Basic", name="nic1")
nic2 = node2.add_component(model="NIC_Basic", name="nic2")

iface1 = nic1.get_interfaces()[0]
iface2 = nic2.get_interfaces()[0]

# Create FABnet IPv4 network
net = slice.add_l3network(
    name="fabnet",
    interfaces=[iface1, iface2],
    type="IPv4"
)

slice.submit(wait=True)

# Add routes for FABnet connectivity
gateway = net.get_gateway()
node1.add_route(subnet=fablib.FABNETV4_SUBNET, next_hop=gateway)
node2.add_route(subnet=fablib.FABNETV4_SUBNET, next_hop=gateway)

# Now nodes can reach each other via FABnet
stdout, stderr = node1.execute(f"ping -c 3 {iface2.get_ip_addr()}")
print(stdout)
```

### Pattern 5: Simple FABnet (One-Liner)

The easiest way to add FABnet connectivity to a node.

```python
slice = fablib.new_slice(name="simple-fabnet")

node1 = slice.add_node(name="node1", site="TACC")
node2 = slice.add_node(name="node2", site="STAR")

# add_fabnet handles NIC, network, and routing in one call
node1.add_fabnet(net_type="IPv4")
node2.add_fabnet(net_type="IPv4")

slice.submit(wait=True)
```

### Pattern 6: GPU Experiment

Find a site with GPUs, provision a node, install drivers, and verify.

```python
# Find a site with an available Tesla T4 GPU
site = fablib.get_random_site(
    filter_function=lambda row: row["tesla_t4_available"] > 0
)

slice = fablib.new_slice(name="gpu-experiment")

node = slice.add_node(
    name="gpu-node",
    site=site,
    cores=8,
    ram=32,
    disk=100,
    image="default_ubuntu_22"
)

# Attach a GPU
node.add_component(model="GPU_TeslaT4", name="gpu1")

slice.submit(wait=True)

# Install NVIDIA drivers
node.execute("sudo apt-get update && sudo apt-get install -y nvidia-driver-535")

# Reboot to load the driver
node.execute("sudo reboot")

# Wait for SSH to come back after reboot
slice.wait_ssh(timeout=600)

# Verify GPU
stdout, stderr = node.execute("nvidia-smi")
print(stdout)
```

### Pattern 7: NVMe Storage

Attach and configure an NVMe drive.

```python
site = fablib.get_random_site(
    filter_function=lambda row: row["nvme_available"] > 0
)

slice = fablib.new_slice(name="nvme-experiment")

node = slice.add_node(
    name="storage-node",
    site=site,
    cores=4,
    ram=16,
    disk=10,
    image="default_ubuntu_22"
)

# Attach NVMe drive
node.add_component(model="NVME_P4510", name="nvme1")

slice.submit(wait=True)

# Auto partition, format, and mount the NVMe
node.get_storage("nvme1").configure_nvme(mount_point="/mnt/nvme")

# Verify
stdout, stderr = node.execute("df -h /mnt/nvme")
print(stdout)
```

### Pattern 8: Persistent Storage Volumes

Attach a persistent storage volume that survives slice deletion.

```python
slice = fablib.new_slice(name="persistent-storage")

node = slice.add_node(name="node1", site="TACC")

# Add a persistent storage volume
storage = node.add_storage(name="my-persistent-vol", auto_mount=False)

slice.submit(wait=True)

# Get the device name and mount it
device = storage.get_device_name()
node.execute(f"sudo mkfs.ext4 {device}")
node.execute(f"sudo mkdir -p /mnt/data && sudo mount {device} /mnt/data")
```

### Pattern 9: Non-Blocking Submit

Submit a slice without waiting, then poll and configure later.

```python
slice = fablib.new_slice(name="async-experiment")

node = slice.add_node(name="node1", site="TACC")

# Submit without blocking
slice.submit(wait=False)

# ... do other work ...

# Later: wait for SSH and run post-boot configuration
slice.wait_ssh(timeout=1800)
slice.post_boot_config()
```

### Pattern 10: SmartNIC with Sub-Interfaces (VLANs)

Create VLAN-tagged sub-interfaces on a ConnectX SmartNIC.

```python
slice = fablib.new_slice(name="vlan-experiment")

node = slice.add_node(name="node1", site="TACC")

# Add a ConnectX-6 SmartNIC
nic = node.add_component(model="NIC_ConnectX_6", name="smartnic1")
iface = nic.get_interfaces()[0]

# Create sub-interfaces for different VLANs
sub1 = iface.add_sub_interface(name="vlan100", vlan=100, bw=10)
sub2 = iface.add_sub_interface(name="vlan200", vlan=200, bw=10)
```

### Pattern 11: Multi-Node Cluster with Shared Network

Build a compute cluster with multiple nodes sharing an L2 bridge.

```python
slice = fablib.new_slice(name="cluster")

site = fablib.get_random_site(
    filter_function=lambda row: row["cores_available"] >= 32
)

num_workers = 4
interfaces = []

for i in range(num_workers):
    node = slice.add_node(
        name=f"worker-{i}",
        site=site,
        cores=8,
        ram=16,
        disk=50,
        image="default_ubuntu_22"
    )
    nic = node.add_component(model="NIC_Basic", name=f"nic-{i}")
    interfaces.append(nic.get_interfaces()[0])

# Connect all workers with a local L2 bridge
net = slice.add_l2network(
    name="cluster-net",
    interfaces=interfaces,
    type="L2Bridge"
)

slice.submit(wait=True)

# Configure IPs on each worker
for i, node in enumerate(slice.get_nodes()):
    iface = node.get_interfaces()[0]
    node.ip_addr_add(
        addr=f"10.0.0.{i+1}",
        subnet="10.0.0.0/24",
        interface=iface.get_os_interface()
    )
    node.ip_link_up(subnet="10.0.0.0/24", interface=iface.get_os_interface())
```

### Pattern 12: Bulk File Transfer and Software Install

Upload files and install packages across multiple nodes.

```python
for node in slice.get_nodes():
    # Upload configuration files
    node.upload_file("config.yaml", "/home/ubuntu/config.yaml")
    node.upload_file("install.sh", "/home/ubuntu/install.sh")

    # Install software
    node.execute("chmod +x /home/ubuntu/install.sh && /home/ubuntu/install.sh")
```

### Pattern 13: Docker-Based Experiment

Use a pre-built Docker image for containerized workloads.

```python
slice = fablib.new_slice(name="docker-experiment")

node = slice.add_node(
    name="docker-node",
    site=fablib.get_random_site(),
    cores=8,
    ram=32,
    disk=100,
    image="docker_ubuntu_22"    # Docker pre-installed
)

slice.submit(wait=True)

# Pull and run a container
node.execute("docker pull nginx:latest")
node.execute("docker run -d -p 80:80 nginx:latest")

stdout, stderr = node.execute("curl -s http://localhost")
print(stdout)
```

### Pattern 14: Slice Renewal

Extend the lifetime of a running experiment.

```python
from datetime import datetime, timedelta

slice = fablib.get_slice(name="my-experiment")

# Renew for a specific number of days
slice.renew(days=7)

# Or renew to a specific end date
end = datetime.now() + timedelta(days=14)
slice.renew(end_date=end)
```

### Pattern 15: FPGA Experiment

Attach and use an FPGA.

```python
site = fablib.get_random_site(
    filter_function=lambda row: row["fpga_u280_available"] > 0
)

slice = fablib.new_slice(name="fpga-experiment")

node = slice.add_node(
    name="fpga-node",
    site=site,
    cores=16,
    ram=64,
    disk=100,
    image="default_ubuntu_22"
)

node.add_component(model="FPGA_Xilinx_U280", name="fpga1")

slice.submit(wait=True)
```

## Workflow Lifecycle

### Typical Experiment Workflow

```
1. Initialize FablibManager
2. Discover resources (list_sites, get_random_site)
3. Create slice (new_slice)
4. Add nodes (add_node)
5. Add components (add_component, add_storage, add_fabnet)
6. Add networks (add_l2network, add_l3network)
7. Submit (submit)
8. Configure networking (ip_addr_add, ip_route_add, add_route)
9. Execute experiments (execute, upload_file, download_file)
10. Clean up (delete) or Renew (renew)
```

### Error Handling

```python
try:
    slice.submit(wait=True, wait_timeout=1800)
except Exception as e:
    print(f"Slice submission failed: {e}")
    slice.delete()
    raise

# Retry SSH connections
try:
    slice.wait_ssh(timeout=600)
except Exception as e:
    print(f"SSH failed: {e}")
    # Attempt post-boot config manually
    slice.post_boot_config()
```

### Resource Cleanup

Always clean up slices when done to release resources for other users:

```python
# Delete a specific slice
slice = fablib.get_slice(name="my-experiment")
slice.delete()

# Delete ALL slices (use with caution)
fablib.delete_all(progress=True)
```

## FPGA Provisioning

### FPGA Component

```python
node.add_component(model="FPGA_Xilinx_U280", name="fpga1")

# Find sites with FPGAs
site = fablib.get_random_site(
    filter_function=lambda x: x['fpga_u280_available'] > 0
)
```

### PCI Rescan After Flashing

```python
node.rescan_pci(component_name="fpga1")
stdout, _ = node.execute("lspci | grep Xilinx")
```

Three flashing workflows are available:
- **ESnet** — Docker-based with `esnet-smartnic-fw` (CMAC interfaces, `sn-cli`)
- **NEU** — Vivado Lab Tools CLI with `.mcs` bitfiles
- **XDMA** — Alveo shell via `xbflash2`

All tools are downloaded from `resources.fabric-testbed.net` with `fpga_tools` credentials. Recommended node: 8 cores, 32 GB RAM, 200 GB disk, `docker_ubuntu_20` image.

## Precision Timing (PTP & OWL)

### PTP-Capable Sites

```python
sites = fablib.get_random_sites(
    count=2,
    filter_function=lambda x: x['ptp_capable'] is True and x['state'] == 'Active'
)
```

### PTP Installation (Ansible)

```python
repo = "/tmp/ptp-main"
node.execute(
    f"git clone --branch main https://github.com/fabric-testbed/ptp.git {repo} && "
    f"cd {repo}/ansible && ansible-playbook --connection=local "
    f"--inventory 127.0.0.1, --limit 127.0.0.1 playbook_fabric_experiment_ptp.yml"
)
```

### OWL (One-Way Latency) Measurements

```python
from mflib import owl

owl.check_owl_prerequisites(slice)

image_name = "fabrictestbed/owl:0.2.0"
for node in nodes:
    node.execute(f"sudo docker pull {image_name}")

# Start on specific link
owl.start_owl(slice, src_node=node1, dst_node=node2,
              img_name=image_name, probe_freq=10, duration=600)

# Start on all links
owl.start_owl_all(slice, img_name=image_name, probe_freq=10, duration=600)

# Check, stop, download
owl.check_owl_all(slice)
owl.stop_owl_all(slice)
owl.download_output(node, local_output_dir)
```

OWL output: PCAP files in `/home/rocky/owl-output/` named `{dest_ip}.pcap`.

## Containers & Kubernetes

### Docker on FABRIC

Use Docker-ready images: `docker_rocky_8`, `docker_ubuntu_20`.

```python
node.add_post_boot_upload_directory('node_tools', '.')
node.add_post_boot_execute('node_tools/enable_docker.sh {{ _self_.image }}')
```

### Kubernetes Cluster

Use `default_ubuntu_22` with L3 FABNetv4 for cross-site clusters:

```python
# Controller + worker nodes with L3 network
net = slice.add_l3network(name="net1", type="IPv4")
ctrlr = slice.add_node(name="controller", site=site1, cores=8, ram=32, image="default_ubuntu_22")
iface = ctrlr.add_component(model="NIC_Basic", name="nic1").get_interfaces()[0]
iface.set_mode("auto")
net.add_interface(iface)
ctrlr.add_route(subnet=fablib.FABNETV4_SUBNET, next_hop=net.get_gateway())
```

K8s workflow: install prerequisites → reboot → `slice.wait_ssh()` + `node.config()` → install K8s → init control plane → deploy Flannel CNI → join workers.

## Facility Ports & Port Mirroring

### Facility Ports (Inter-Testbed)

```python
fp = slice.add_facility_port(
    name="Chameleon-TACC",   # or "Chameleon-StarLight", "Utah-Cloudlab-Powder"
    site="TACC",
    vlan="3100"              # VLAN from external testbed
)
fp_iface = fp.get_interfaces()[0]
fp_iface.set_mode("manual")
net.add_interface(fp_iface)
```

Available: `Chameleon-TACC` (TACC), `Chameleon-StarLight` (STAR), `Utah-Cloudlab-Powder` (UTAH).

### Port Mirroring

```python
mirror_port_name = node.get_interfaces()[0].get_peer_port_name()

listener_iface = listener.add_component(model="NIC_ConnectX_5", name="pmnic").get_interfaces()[0]

pmnet = slice.add_port_mirror_service(
    name="mirror",
    mirror_interface_name=mirror_port_name,
    receive_interface=listener_iface,
    mirror_direction="both"   # "rx", "tx", or "both"
)
```

Requires `Net.PortMirror` project permission. Cross-slice mirroring is supported.

## Programmable Networking

### P4 Tofino Switches

```python
switch = slice.add_switch(name="p4-switch", site=site)
iface1 = switch.get_interfaces()[0]
iface2 = switch.get_interfaces()[1]
net1.add_interface(iface1)
net2.add_interface(iface2)
```

Uses interactive `execute(command=[("cmd", r"regex", timeout)])` for SDE compilation and switch daemon.

### BlueField DPU

```python
node.add_component(model="NIC_ConnectX_7_400", name="nic1")  # or NIC_ConnectX_7_100

# After submit, push BFB image
bluefield = node.get_component(name="nic1")
bluefield.configure()

# RShim management: 192.168.100.1 (host) ↔ 192.168.100.2 (DPU)
```

Use `dpu_ubuntu_24` image. DPU console: `screen /dev/rshim0/console`.

### DPDK SmartNIC

Requires dedicated NICs (`NIC_ConnectX_5` or `NIC_ConnectX_6`), IOMMU/hugepages (GRUB + reboot), and Mellanox driver installation. Use `node.pin_cpu(component_name='nic1')` and `node.numa_tune()` for optimal performance.

### Open vSwitch

```python
node.execute("sudo apt-get install -y openvswitch-switch")
node.execute("sudo ovs-vsctl add-br br0")
node.execute(f"sudo ovs-vsctl add-port br0 {os_iface}")
node.execute("sudo ovs-vsctl set bridge br0 stp_enable=true")
```

NIC_Basic SR-IOV constraint: bridge and host nodes must be on different physical hosts.

## Benchmarking (iPerf3)

### Basic iPerf3

```python
# Server
node.execute("docker run -d --rm --network host "
             "fabrictestbed/slice-vm-rocky8-multitool:0.0.2 iperf3 -s -1")

# Client (4 parallel streams, 30s, 10s omit)
node.execute(f"docker run --rm --network host "
             f"fabrictestbed/slice-vm-rocky8-multitool:0.0.2 "
             f"iperf3 -c {server_addr} -P 4 -t 30 -i 10 -O 10")
```

### Performance Optimization

```python
node.pin_cpu(component_name='nic1')  # Pin vCPUs to NIC's NUMA node
node.numa_tune()                      # Pin memory to same NUMA node
node.os_reboot()                      # Reboot required

slice.wait_ssh()
for n in slice.get_nodes():
    n.config()  # Re-configure interfaces after reboot
```

Use `host_tune.sh` for kernel-level TCP/buffer tuning. SmartNIC tiers: NIC_Basic ~10 Gbps, ConnectX-5 ~25 Gbps, ConnectX-6 ~100 Gbps.

## VPN & Tunnels

### Tailscale Mesh VPN

```python
ts_key = "tskey-auth-XXXXXXXX"
node.execute(f"curl -fsSL https://tailscale.com/install.sh | sh && "
             f"sudo tailscale up --authkey {ts_key}")

# IMPORTANT: Logout before deleting slice
node.execute("sudo tailscale logout")
```

### SSH Tunnels

```python
fablib.create_ssh_tunnel_config(overwrite=True)

# From laptop:
# ssh -L 127.0.0.1:PORT:127.0.0.1:PORT -i key -F ssh_config user@mgmt_ip
```

## Application Recipes

### Ollama LLM on GPU

```python
node.execute("curl -fsSL https://ollama.com/install.sh | sh")
# Set OLLAMA_HOST=0.0.0.0 for remote access via FABNet
node.execute("ollama pull deepseek-r1:7b")
```

### DHCP Server

```python
server.execute("sudo apt-get install -y isc-dhcp-server")
# Configure /etc/dhcp/dhcpd.conf with subnet range
client.execute(f"sudo dhclient {os_iface}")
```

### Sub-Interfaces (VLANs)

```python
nic = node.add_component(model="NIC_ConnectX_6", name="nic1").get_interfaces()[0]
sub1 = nic.add_sub_interface("child1", vlan="100")
sub1.set_mode("auto")
net1.add_interface(sub1)
```

Requires dedicated NICs (ConnectX-5/6/7), not NIC_Basic.

### BGP Peering

Uses PEERING testbed client with FABNet IPv6. Requires PEERING credentials.

### pmacctd (NetFlow/sFlow)

Traffic accounting with CSV, IPFIX, or JSON output on L2 networks.

## Advanced Topics

### Modifying Running Slices

Add or remove resources from a running slice:

```python
slice = fablib.get_slice(name="my-experiment")

# Add a new node to the existing slice
new_node = slice.add_node(name="new-worker", site="TACC", cores=4, ram=8)

# Apply the modification
slice.modify(wait=True, wait_timeout=600)
slice.modify_accept()
```

### External Network Connectivity (IPv4Ext / IPv6Ext)

Give nodes public internet access:

```python
slice = fablib.new_slice(name="internet-access")

node = slice.add_node(name="node1", site="TACC")
nic = node.add_component(model="NIC_Basic", name="nic1")
iface = nic.get_interfaces()[0]

# IPv4Ext provides routable public IPs
net = slice.add_l3network(
    name="ext-net",
    interfaces=[iface],
    type="IPv4Ext"
)

slice.submit(wait=True)
```

### Working with Multiple Slices

```python
# List and filter slices
slices_df = fablib.list_slices(output="pandas", quiet=True)

# Iterate over active slices
for _, row in slices_df.iterrows():
    if row["State"] == "StableOK":
        s = fablib.get_slice(name=row["Name"])
        print(f"Slice: {s.get_slice_id()}")
```

### Scheduled Slice Start

Reserve resources for a future time:

```python
from datetime import datetime, timedelta

future_start = datetime.now() + timedelta(hours=2)

slice.submit(
    wait=False,
    lease_start_time=future_start
)
```

## Troubleshooting

| Issue | Diagnosis | Solution |
|-------|-----------|----------|
| Slice stuck in "Configuring" | Resources may be unavailable | Try a different site; check `list_sites` for availability |
| SSH connection refused | Node not fully booted | Use `wait_ssh(timeout=1800)` with longer timeout |
| "Insufficient resources" | Site lacks requested cores/RAM/components | Use `get_random_site` with appropriate `filter_function` |
| Network interfaces not configured | Post-boot config didn't run | Call `slice.post_boot_config()` manually |
| GPU not visible (`nvidia-smi` fails) | Driver not installed or reboot needed | Install drivers, reboot, then `wait_ssh()` |
| NVMe not accessible | Drive not partitioned/formatted | Use `configure_nvme(mount_point="/mnt/nvme")` |
| Token expired | Session timeout | Re-initialize `FablibManager()` to refresh tokens |
| Slice expired | Lease ended | Renew with `slice.renew(days=N)` before expiry |

## Reference: Complete Minimal Example

```python
from fabrictestbed_extensions.fablib.fablib import FablibManager

# Initialize
fablib = FablibManager()

# Create experiment
slice = fablib.new_slice(name="hello-fabric")

node = slice.add_node(
    name="node1",
    site=fablib.get_random_site(),
    cores=2,
    ram=8,
    disk=10,
    image="default_ubuntu_22"
)

# Deploy
slice.submit(wait=True)

# Run experiment
stdout, stderr = node.execute("echo 'Hello, FABRIC!'")
print(stdout)

# Clean up
slice.delete()
```

## Reference: Full Multi-Site Networking Example

```python
from fabrictestbed_extensions.fablib.fablib import FablibManager
from ipaddress import IPv4Network

fablib = FablibManager()

slice = fablib.new_slice(name="multi-site-network")

# Create nodes on different sites
sites = fablib.get_random_sites(count=3, avoid=["EDC"])

nodes = []
interfaces = []
for i, site in enumerate(sites):
    node = slice.add_node(
        name=f"node-{i}",
        site=site,
        cores=4,
        ram=8,
        disk=20,
        image="default_ubuntu_22"
    )
    nic = node.add_component(model="NIC_Basic", name=f"nic-{i}")
    iface = nic.get_interfaces()[0]
    nodes.append(node)
    interfaces.append(iface)

# Create FABnet L3 network across all sites
net = slice.add_l3network(
    name="cross-site-net",
    interfaces=interfaces,
    type="IPv4"
)

# Submit and wait
slice.submit(wait=True)

# Configure routing on all nodes
gateway = net.get_gateway()
for node in nodes:
    node.add_route(subnet=fablib.FABNETV4_SUBNET, next_hop=gateway)

# Verify cross-site connectivity
for i, src in enumerate(nodes):
    for j, dst in enumerate(nodes):
        if i != j:
            dst_ip = interfaces[j].get_ip_addr()
            stdout, stderr = src.execute(f"ping -c 1 -W 5 {dst_ip}")
            status = "OK" if "1 received" in stdout else "FAIL"
            print(f"{src.get_name()} -> {dst.get_name()} ({dst_ip}): {status}")

# Clean up
slice.delete()
```
