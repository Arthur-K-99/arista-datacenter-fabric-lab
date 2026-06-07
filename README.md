# 📖 Runbook: Zero to EVPN/VXLAN Data Center Automation

This repository contains the declarative source for the lab. Runtime state,
generated switch configurations, service databases, credentials, and Python
virtual environments are intentionally kept out of version control.

## Quick Start

### Prerequisites

- Docker and Docker Compose
- Containerlab
- Python 3.11+
- A licensed Arista cEOS image available as
  `ghcr.io/arthur-k-99/arista-ceos:4.30.2f`, or an updated image reference in
  `containerlab/fabric.clab.yml`

### Install Automation Dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
ansible-galaxy collection install -r requirements.yml
```

### Start NetBox and Gitea

```bash
cp netbox.env.example netbox.env
```

Replace every `change-me` value in `netbox.env`, then start the services:

```bash
docker compose up -d
docker compose ps
```

Create a NetBox API token in the NetBox UI, then export it for Ansible:

```bash
export NETBOX_API_URL=http://localhost:8000
export NETBOX_API_TOKEN='<your-netbox-api-token>'
```

### Build and Configure the Fabric

```bash
cd automation/ansible
ansible-playbook 01_build_netbox_foundation.yml
ansible-playbook 02_build_netbox_topology.yml
ansible-playbook 03_build_netbox_data.yml
cd ../..

sudo containerlab deploy -t containerlab/fabric.clab.yml

cd automation/ansible
ansible-playbook 04_deploy_fabric.yml
```

Destroy the switch containers when finished:

```bash
sudo containerlab destroy -t containerlab/fabric.clab.yml --cleanup
```

## Repository Safety

The following paths contain generated, mutable, or sensitive local state and
must remain untracked:

- `netbox.env`
- `venv/` and `.venv/`
- `containerlab/clab-*/`
- `gitea/data/`
- `netbox/`
- `automation/ansible/configs/*.cfg`

Never commit NetBox API tokens, service secrets, generated SSH/TLS keys,
database files, rendered configurations, or device support bundles. If a token
or key is committed, revoke or rotate it and remove it from Git history.

## 1. Executive Summary & Architecture Overview

### The Goal
The purpose of this architecture is to transition from manual, error-prone CLI configurations to a declarative, **Source of Truth (SoT) driven automation pipeline**. In this model, the "state" of the network lives entirely outside of the hardware. The switches act as "dumb pipes" that merely reflect the variables stored in the NetBox database, generated via Jinja2 templates, and pushed via Ansible.

### The Stack
*   **Virtualization:** Containerlab (running Docker containers for network nodes).
*   **Network OS:** Arista cEOS (Containerized Extensible Operating System).
*   **Source of Truth (SoT):** NetBox (PostgreSQL backend, API-first architecture).
*   **Automation Engine:** Ansible.
*   **Templating:** Jinja2.

### The Network Design
The lab models a modern Leaf-Spine (Clos) architecture:
*   **2 Spines:** Pure Layer 3 transit nodes acting as BGP EVPN Route Reflectors.
*   **4 Leafs:** Top-of-Rack (ToR) switches providing Layer 2 / Layer 3 access to downstream servers.
*   **2 Borders:** Dedicated egress/ingress leaves for external WAN/Internet routing.
*   **The Underlay:** eBGP IPv6-Unnumbered. This completely eliminates the need to manage /30 or /31 IPv4 point-to-point subnets on physical cables.
*   **The Overlay:** EVPN/VXLAN. This stretches Layer 2 domains (VLANs) across the routed Layer 3 underlay using UDP encapsulation, utilizing BGP to sync MAC addresses and IPs dynamically.

---

## 2. Phase 1: Environment & Virtual Infrastructure

### Containerlab Basics
Containerlab is the foundation of this lab. It allows us to spin up complex network topologies using standard Docker containers, wiring them together using Linux `veth` (virtual ethernet) pairs to simulate physical copper/fiber cables. 

### The Topology File (`clab.yml`)
The entire physical infrastructure is defined as infrastructure-as-code in a single YAML file. It defines the management network (typically a `172.x.x.x` Docker bridge network) and the exact images to be used for the nodes.

### The Virtual Wiring Matrix
Within the `clab.yml` file, the `links` array dictates the physical cable matrix. 
For example: `endpoints: ["leaf1:eth1", "spine1:eth1"]` 
This directive creates a virtual wire tying `Ethernet1` on Leaf 1 directly to `Ethernet1` on Spine 1. **Crucially, because we do not deploy access ports (e.g., Ethernet7) in this file, the virtual switches do not instantiate that hardware.** All verification is done using Switched Virtual Interfaces (SVIs).

### Deploying the Nodes
By executing `sudo containerlab deploy -t containerlab/fabric.clab.yml`, Containerlab performs the following:
1. Pulls the Arista cEOS images.
2. Mounts their `Management0` interfaces to the Docker bridge, assigning them deterministic IP addresses.
3. Wires the data-plane ports together based on the link matrix.
4. Boots the nodes into a blank, unconfigured state, ready for management via SSH/API.

## 3. Phase 2: The Source of Truth (NetBox Foundation)

### The "State-External" Philosophy
In traditional networking, the switch's `startup-config` is the source of truth. If a switch dies, the state dies with it. This architecture inverts that paradigm. **NetBox is the absolute Source of Truth (SoT).** The switches are completely ephemeral; if one is destroyed, we deploy a blank node, run Ansible, and it immediately assumes its identity based on the NetBox database. 

### The Infrastructure Data Model
Before we can assign an IP address, NetBox requires a strict, hierarchical physical data model. This ensures data consistency and prevents orphaned configurations:
1.  **Site (`clab-fabric`):** The logical datacenter boundary.
2.  **Manufacturer (`Arista`):** Determines the underlying OS logic.
3.  **Device Type (`cEOS`):** Defines the hardware template.
4.  **Device Role (`Spine`, `Leaf`, `Border`):** This is critical. We use the Device Role to group nodes dynamically in Ansible (e.g., executing the EVPN tasks only on `Leaf` and `Border` roles).

### Interface Modeling & The Primary IP
Interfaces in NetBox are strictly typed. 
*   Physical transit links are modeled as `10gbase-x`.
*   Virtual endpoints are modeled as `virtual`.
To make the switches routable via the management plane, we configure `Management0`. Crucially, we must tag the management IP as the **Primary IPv4** address of the device object in NetBox. This tells the NetBox API: *"When external systems ask for this device's IP, hand them this specific address."*

### The `local_context_data` JSON Blob
While NetBox has native fields for IPs and hardware, it does not have native fields for BGP ASNs, VXLAN VNIs, or Tenant VLANs. To store these, we utilize `local_context_data`. 
This is a raw, unstructured JSON dictionary attached to the Device object. 
*   *Example payload:* `{"bgp_asn": 65001, "vtep_ip": "10.1.1.21/32"}`
*   *Warning:* Because it is a single JSON blob in the PostgreSQL database, executing an API PUT/PATCH request to add a new key will **overwrite the entire dictionary**. All updates to context data must push the unified, complete state.

---

## 4. Phase 3: The Automation Engine (Ansible & Inventory)

### The Ansible Environment (`ansible.cfg`)
To make Ansible interface seamlessly with virtual, containerized infrastructure, we override several default behaviors:
*   `host_key_checking = False`: Containerlab dynamically generates SSH keys on every deployment. Disabling this prevents fatal SSH fingerprint mismatches.
*   `inventory = netbox_inventory.yml`: Points Ansible to our dynamic inventory plugin rather than a static `hosts.ini` file.

### The Dynamic Inventory Plugin (`netbox.netbox.nb_inventory`)
Ansible does not inherently know how to talk to NetBox. We use the official NetBox collection plugin to query the REST API and translate the JSON response into Ansible's internal `hostvars` dictionary. 

### The `interfaces: true` Directive
By default, the plugin only pulls device names and IPs to save API calls. By setting `interfaces: true`, we force the plugin to query the NetBox DCIM Cables API. 
This populates an `interfaces` list inside `hostvars`. Because Containerlab wired our `veth` interfaces, NetBox reflects this. Ansible can now see a complex dictionary for `Ethernet1` that includes a `link_peers` array, detailing exactly which remote device and remote port is on the other end of the wire. This is the mechanism that allows our Jinja2 templates to build dynamic BGP peerings without hardcoded IP subnets.

### The Data Flattening Architecture (`compose` block)
NetBox supports Configuration Context inheritance (e.g., assigning an ASN to a "Site" and letting devices inherit it). Because of this, the NetBox API often returns context data wrapped in Python lists `[ {"bgp_asn": 65001} ]` to represent layers of inheritance. 

If Jinja2 attempts to read `local_context_data.bgp_asn` from this list wrapper, the template compilation will fatally crash (`object of type 'list' has no attribute`).

To build a fault-tolerant pipeline, we use the `compose` dictionary in the inventory file to sanitize the data **before** it reaches Jinja2.
```yaml
compose:
  bgp_asn: local_context_data.bgp_asn
  vtep_ip: local_context_data.vtep_ip | default('')

```

**The Architectural Impact:**

1. **Extraction:** It reaches into the nested JSON, extracts the specific values, and elevates them to top-level Ansible variables (`{{ bgp_asn }}`).
2. **Safety (`default('')`):** If a switch (like a Spine) lacks a VTEP IP, it assigns a blank string rather than crashing with an `undefined` variable error.
3. **Template Simplicity:** Our Jinja2 templates become incredibly clean, acting as "dumb" text generators rather than complex data-parsing engines.

## 5. Phase 4: Building the Routed Underlay (eBGP)

### The Architectural Choice: eBGP with IPv6 Unnumbered
Historically, building a routed fabric meant assigning a unique `/30` or `/31` IPv4 subnet to every single physical cable. In a massive Clos fabric, this requires complex IPAM (IP Address Management) and creates bloated configuration files. 

By utilizing **IPv6 Unnumbered**, we eliminate cable-level IPAM entirely. The switches use IPv6 Router Advertisements (RA) to dynamically discover who is plugged into the other end of the wire. We then build eBGP peerings over those Link-Local IPv6 addresses, and negotiate an IPv4 Address Family with the `next-hop address-family ipv6 originate` command. The only IPv4 address required on the entire switch is the `Loopback0` Router-ID.

### The Jinja2 Cable Matrix Engine
To automate this, our Jinja2 template does not rely on static neighbor IPs. Instead, it dynamically calculates the peerings at runtime by executing cross-host variable lookups.

```jinja2
{% for intf in interfaces %}
{% if intf.name.startswith('Ethernet') %}
{% set peer = intf.link_peers[0] %}
{% set neighbor_name = peer.device.name %}
{% set neighbor_asn = hostvars[neighbor_name]['bgp_asn'] %}
   neighbor interface {{ intf.name }} peer-group UNDERLAY remote-as {{ neighbor_asn }}
{% endif %}
{% endfor %}

```

**How it works:**

1. Ansible loops through the physical cables pulled from NetBox.
2. It identifies the neighbor's exact hostname (`peer.device.name`).
3. It reaches across Ansible's memory into the `hostvars` dictionary of the *neighboring* switch to extract its ASN.
4. It writes the configuration line.

This is the definition of Intent-Based Networking: we just tell the switches to "peer with whoever NetBox says you are plugged into."

---

## 6. Phase 5: Building the EVPN/VXLAN Overlay

### The Overlay Philosophy

If the Underlay is the "plumbing" (getting packets from Switch A to Switch B), the Overlay is the "water" (the actual customer data). We use **VXLAN** in the data plane to encapsulate Layer 2 Ethernet frames inside UDP packets, and **BGP EVPN** in the control plane to advertise MAC addresses and IPs, completely eliminating traditional spanning-tree and network flooding.

### The API "Overwrite" Danger & The `omit` Filter

When pushing the Overlay variables (Tenant VLAN, VNI, VTEP IP) to the NetBox `local_context_data` dictionary, we must push them concurrently with the Underlay ASN variables.
The NetBox API treats dictionary updates as absolute; it does not merge keys. If you send an API request with only the VXLAN data, it will completely wipe out the BGP ASNs.

Furthermore, Spines do not participate in the VXLAN overlay, meaning they do not get a VTEP IP. To handle a unified payload cleanly without crashing the API or sending null data to Spines, we utilize the Ansible `omit` filter:

```yaml
vtep_ip: "{{ item.vtep | default(omit) }}"

```

If a VTEP is not defined in our data model (e.g., for `spine1`), Ansible strips the key from the JSON payload entirely before sending it to NetBox.

### Role-Based Template Rendering (`{% if vtep_ip %}`)

We use one single "Master Template" for the entire datacenter. The template intelligently adapts to the role of the switch. By wrapping the VXLAN, VLAN, and EVPN address-family blocks in `{% if vtep_ip %}` conditionals, the template automatically writes pure Layer-3 configurations for Spines, and complex Layer-2/Layer-3 Boundary configurations for Leafs and Borders.

*Note on Silent Failures:* It is critical that `vtep_ip` is extracted as a top-level variable in the inventory `compose` block. If Jinja2 attempts to evaluate `{% if local_context_data.vtep_ip is defined %}` and the parent dictionary was stripped by the inventory plugin, Jinja2 will fail silently, returning `False` and skipping the entire VXLAN generation without throwing an error.

---

## 7. Phase 6: Verification & The Data Plane

### Verifying the Control Plane

Once the configurations are pushed, the fabric's control plane must be verified from the CLI.

1. `show bgp evpn summary`: Verifies that BGP peerings are established over the IPv6 Link-Local addresses, and that EVPN prefixes (Type-2, Type-3 routes) are being actively exchanged.
2. `show vxlan vtep`: Verifies that the Leaf switches have dynamically discovered all remote VTEPs in the fabric via the Spines (Route Reflectors) and built the VXLAN tunnel replication lists.

### The Data Plane SVI Test & BUM Traffic Mechanics

To test the data plane without attaching physical servers, we instantiate Switched Virtual Interfaces (SVIs) for the Tenant VLAN on two disparate Leaf switches and initiate an SVI-to-SVI ICMP ping.

**The "Empty MAC Table" Phenomenon:**
During an SVI-to-SVI ping, the MAC address table (`show mac address-table`) and the EVPN MAC/IP table (`show bgp evpn route-type mac-ip`) will appear empty for the remote SVI, even though the ping succeeds.

This occurs because:

1. The `redistribute learned` EVPN command only triggers BGP updates for MAC addresses dynamically learned on physical access ports. SVIs are internal, logical interfaces, and thus are not injected into the BGP Type-2 table.
2. The ping succeeds because the fabric gracefully falls back to **BUM (Broadcast, Unknown Unicast, Multicast) Replication**.
3. The initiating Leaf generates an ARP request. Because the MAC is unknown, it encapsulates the broadcast in VXLAN and utilizes the **EVPN Type-3 (Inclusive Multicast)** route table to flood the encapsulated ARP request to every known VTEP.
4. The remote Leaf decapsulates the packet, recognizes its own SVI IP, and replies directly. The remote MAC is then temporarily cached in the software ARP table (`show arp`), rather than the hardware MAC bridging table.

This successfully proves that both point-to-point tunneling and fabric-wide broadcast replication are functioning perfectly.
