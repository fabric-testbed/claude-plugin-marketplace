---
name: fabric-facility-ports
description: Connect FABRIC to external testbeds via facility ports and set up port mirroring
allowed-tools:
  - Read
  - Grep
  - Glob
  - Write
  - Edit
  - Bash
---

# Instructions

When invoked, generate code for inter-testbed connectivity and traffic monitoring. Two main capabilities:

1. **Facility Ports** — Connect FABRIC to external testbeds (Chameleon, CloudLab) via L2 or L3
2. **Port Mirroring** — Mirror traffic from one interface to a listener node for analysis

Help the user set up the right connectivity and generate complete code.

# API Reference

## Adding a Facility Port

```python
facility_port = slice.add_facility_port(
    name: str,       # Facility port name (e.g., 'Chameleon-TACC')
    site: str,       # FABRIC site where the port is located
    vlan: str,       # VLAN ID from external testbed (as string)
) -> Component
```

## Available Facility Ports

| Name | Site | External Testbed |
|------|------|------------------|
| `Chameleon-TACC` | `TACC` | Chameleon at TACC |
| `Chameleon-StarLight` | `STAR` | Chameleon at Chicago |
| `Utah-Cloudlab-Powder` | `UTAH` | CloudLab/Powder at Utah |

## Listing Facility Ports

```python
fablib.list_facility_ports()
```

## Port Mirroring

```python
pmnet = slice.add_port_mirror_service(
    name: str,                       # Service name
    mirror_interface_name: str,      # Peer port name to mirror
    receive_interface: Interface,    # Listener interface
    mirror_interface_vlan: str = None,  # Optional VLAN filter
    mirror_direction: str = 'both',    # 'rx', 'tx', or 'both'
)
```

## Getting Peer Port Info

```python
mirror_port_name = node.get_interfaces()[0].get_peer_port_name()
mirror_port_vlan = node.get_interfaces()[0].get_peer_port_vlan()
```

# Patterns

## L2 Connection to Chameleon

```python
from fabrictestbed_extensions.fablib.fablib import FablibManager
from ipaddress import IPv4Address, IPv4Network

fablib = FablibManager()

fabric_site = "TACC"
facility_port = "Chameleon-TACC"
network_vlan = "3100"  # VLAN from Chameleon network

subnet = IPv4Network("192.168.100.0/24")
available_ips = list(subnet.hosts())

slice = fablib.new_slice(name="chameleon-l2")

# Create L2 network
net = slice.add_l2network(name="inter-testbed-net", subnet=subnet)

# FABRIC node
node = slice.add_node(name="fabric-node", site=fabric_site, cores=4, ram=16, disk=50)
node_iface = node.add_component(model="NIC_Basic", name="nic1").get_interfaces()[0]
node_iface.set_mode("config")
net.add_interface(node_iface)

# Facility port
fp = slice.add_facility_port(name=facility_port, site=fabric_site, vlan=network_vlan)
fp_iface = fp.get_interfaces()[0]
fp_iface.set_mode("manual")
net.add_interface(fp_iface)

slice.submit()
```

```python
# Configure IP on FABRIC node
node = slice.get_node(name="fabric-node")
node_iface = node.get_interface(network_name="inter-testbed-net")
node_iface.ip_addr_add(addr=available_ips[10], subnet=subnet)

# Test connectivity to Chameleon
chameleon_ip = "192.168.100.5"  # IP assigned on Chameleon side
stdout, _ = node.execute(f"ping -c 5 {chameleon_ip}")
print(stdout)
```

## L3 FABNetv4 Connection to Chameleon

```python
fabric_site = "TACC"
facility_port_name = "Chameleon-TACC"
network_vlan = "3100"

slice = fablib.new_slice(name="chameleon-fabnet")

# FABRIC node with FABNet
node = slice.add_node(name="fabric-node", site=fabric_site, cores=4, ram=16, disk=50)
node.add_fabnet()

# Facility port on FABNet L3
fp = slice.add_facility_port(
    name=facility_port_name, site=fabric_site, vlan=network_vlan
)
fp_iface = fp.get_interfaces()[0]
fabric_net = slice.add_l3network(
    name="facility_port_fabnetv4", interfaces=[fp_iface]
)

slice.submit()
```

```python
# Get network parameters after submission
fabric_network = slice.get_network("facility_port_fabnetv4")
subnet = fabric_network.get_subnet()
gateway_ip = fabric_network.get_gateway()

print(f"Subnet: {subnet}")
print(f"Gateway: {gateway_ip}")
```

## L2 Connection to CloudLab

```python
fabric_site = "UTAH"
facility_port_name = "Utah-Cloudlab-Powder"
network_vlan = "3101"  # Pre-specified VLAN for CloudLab

subnet = IPv4Network("10.10.1.0/24")

slice = fablib.new_slice(name="cloudlab-l2")

net = slice.add_l2network(name="cloudlab-net", subnet=subnet)

node = slice.add_node(name="fabric-node", site=fabric_site, cores=4, ram=16, disk=50)
node_iface = node.add_component(model="NIC_Basic", name="nic1").get_interfaces()[0]
node_iface.set_mode("config")
net.add_interface(node_iface)

fp = slice.add_facility_port(name=facility_port_name, site=fabric_site, vlan=network_vlan)
fp_iface = fp.get_interfaces()[0]
fp_iface.set_mode("manual")
net.add_interface(fp_iface)

slice.submit()
```

```python
# Configure IP
node = slice.get_node(name="fabric-node")
node_iface = node.get_interface(network_name="cloudlab-net")
node_iface.ip_addr_add(addr=IPv4Address("10.10.1.10"), subnet=subnet)

# Test connectivity
stdout, _ = node.execute("ping -c 5 10.10.1.1")
print(stdout)
```

## Port Mirroring (Within a Slice)

```python
site = fablib.get_random_site()

slice = fablib.new_slice(name="port-mirror")

# Traffic nodes with L2 network
subnet = IPv4Network("192.168.1.0/24")
net = slice.add_l2network(name="data-net", subnet=subnet)

node1 = slice.add_node(name="sender", site=site)
iface1 = node1.add_component(model="NIC_Basic", name="nic1").get_interfaces()[0]
iface1.set_mode("auto")
net.add_interface(iface1)

node2 = slice.add_node(name="receiver", site=site)
iface2 = node2.add_component(model="NIC_Basic", name="nic1").get_interfaces()[0]
iface2.set_mode("auto")
net.add_interface(iface2)

# Listener node with dedicated NIC for mirrored traffic
listener = slice.add_node(name="listener", site=site)
listener_iface = listener.add_component(
    model="NIC_ConnectX_5", name="pmnic"
).get_interfaces()[0]

# Get port to mirror (from sender's interface)
mirror_port_name = iface1.get_peer_port_name()

# Create port mirror service
pmnet = slice.add_port_mirror_service(
    name="mirror-service",
    mirror_interface_name=mirror_port_name,
    receive_interface=listener_iface,
    mirror_direction="both",
)

slice.submit()
```

```python
# Capture mirrored traffic on listener
listener = slice.get_node(name="listener")
listener.execute(
    "sudo tcpdump -i $(ip -o link show | grep -v lo | head -1 | awk '{print $2}' | tr -d ':') "
    "-w /tmp/capture.pcap -c 1000 &"
)

# Generate traffic between sender and receiver
sender = slice.get_node(name="sender")
receiver_addr = slice.get_node(name="receiver").get_interface(
    network_name="data-net"
).get_ip_addr()
sender.execute(f"ping -c 100 {receiver_addr}")
```

## Port Mirroring (Across Slices)

```python
# In the traffic slice, get port name to mirror
traffic_slice = fablib.get_slice(name="traffic-experiment")
traffic_node = traffic_slice.get_node(name="node1")
mirror_port_name = traffic_node.get_interfaces()[0].get_peer_port_name()

# In a separate listener slice
listener_slice = fablib.new_slice(name="mirror-listener")

listener = listener_slice.add_node(name="listener", site=site)
listener_iface = listener.add_component(
    model="NIC_ConnectX_6", name="pmnic"
).get_interfaces()[0]

pmnet = listener_slice.add_port_mirror_service(
    name="cross-slice-mirror",
    mirror_interface_name=mirror_port_name,
    receive_interface=listener_iface,
    mirror_direction="both",
)

listener_slice.submit()
```

## Important Notes

- **Facility port VLAN**: Obtained from the external testbed (Chameleon network segmentation ID, CloudLab pre-assigned)
- **Interface modes**: Use `'manual'` for facility port interfaces, `'config'` for FABRIC node interfaces on L2
- **Port mirroring permission**: Requires `Net.PortMirror` project permission tag
- **Listener NIC**: Use `NIC_ConnectX_5` or `NIC_ConnectX_6` (dedicated NICs) for mirrored traffic
- **Mirror direction**: `'rx'` (ingress only), `'tx'` (egress only), or `'both'`
- **Cross-slice mirroring**: Use `get_peer_port_name()` from the source slice to reference the port in the listener slice
