# SDN Routing and TCP Load Balancer

A Floodlight/OpenFlow 1.3 controller application that combines topology-aware
Layer 3 forwarding with a virtual-IP TCP load balancer. The application is
designed for a Mininet lab environment: hosts communicate across discovered
switch paths, and clients can connect to stable virtual services whose
connections are distributed across backend hosts.

## What This Project Implements

- **Reactive Layer 3 forwarding:** installs IPv4 destination-MAC forwarding
  rules for known hosts across the discovered network topology.
- **Topology response:** recomputes forwarding state when a host, switch, or
  link is added, removed, or changed.
- **Virtual services:** maps a virtual IP (VIP) and virtual MAC address to a
  configured backend server pool.
- **Round-robin backend selection:** chooses the next server when a new TCP
  connection begins with a SYN packet.
- **Transparent NAT-style rewriting:** rewrites destination fields on the
  client-to-server path and source fields on the return path so the client
  continues to communicate with the VIP.
- **Controller ARP replies:** answers ARP requests for each VIP with its
  virtual MAC address.
- **Invalid-flow handling:** returns a TCP RST for VIP TCP traffic that does
  not start a new tracked flow with a SYN.

## Pipeline Design

When both applications are enabled through `loadbalancer.prop`, each
OpenFlow 1.3 switch uses two tables:

| Table | Module | Responsibility |
| --- | --- | --- |
| `0` | `LoadBalancer` | Captures VIP ARP/TCP traffic, installs rewrite rules, and sends all non-VIP traffic onward. |
| `1` | `L3Routing` | Forwards IPv4 frames toward the destination host using topology-derived output ports. |

### L3 Routing

`L3Routing` listens for device, switch, and link events. For every attached
host with an IPv4 address, it performs a reverse breadth-first traversal from
the host's switch through discovered links. Each reached switch receives a
rule matching IPv4 frames addressed to that host MAC and outputting toward the
host's shortest discovered path. Existing rules for the host are removed
before updated rules are installed.

### TCP Load Balancing

For each configured VIP, `LoadBalancer` installs rules that send VIP-related
ARP and TCP packets to the controller. When the controller receives a TCP SYN
for a VIP, it selects a backend in round-robin order and installs two
connection-specific rules with a 20-second idle timeout:

| Direction | Match | Rewrite |
| --- | --- | --- |
| Client to VIP | TCP 4-tuple with VIP destination | Destination MAC/IP become the selected backend's values. |
| Backend to client | Reverse TCP 4-tuple | Source MAC/IP become the virtual service's values. |

Both rewritten directions then continue to the L3 routing table for delivery.

## Repository Layout

```text
.
|-- src/edu/wisc/cs/sdn/apps/
|   |-- l3routing/
|   |   |-- IL3Routing.java
|   |   `-- L3Routing.java
|   |-- loadbalancer/
|   |   |-- LoadBalancer.java
|   |   `-- LoadBalancerInstance.java
|   `-- util/
|       |-- ArpServer.java
|       |-- Host.java
|       `-- SwitchCommands.java
|-- arpserver.prop          # ARP module-only controller profile
|-- l3routing.prop          # ARP plus L3 routing profile
|-- loadbalancer.prop       # ARP, routing, and load-balancer profile
|-- build.xml               # Ant build for the controller application jar
|-- run_mininet.py          # OpenFlow 1.3 Mininet test topologies
|-- webserver.py            # Minimal per-host HTTP demo server
|-- floodlight.patch        # Required Floodlight module registration patch
|-- mininet.patch           # Legacy Mininet OpenFlow 1.3 compatibility patch
`-- fixmininet.sh           # Helper for the Mininet compatibility update
```

The `floodlight-plus` dependency checkout, compiled `.class` files, generated
JARs, and local OS files are intentionally excluded from this repository.
They are third-party dependencies or build/runtime output rather than the
application source.

## Example Virtual Services

The supplied `loadbalancer.prop` configuration defines these services:

| Virtual IP | Virtual MAC | Backends |
| --- | --- | --- |
| `10.0.100.1` | `00:00:01:00:00:01` | `10.0.0.2`, `10.0.0.3` |
| `10.0.110.1` | `00:00:01:10:00:01` | `10.0.0.4`, `10.0.0.6` |

Additional service pools can be configured by editing the
`edu.wisc.cs.sdn.apps.loadbalancer.LoadBalancer.instances` setting using this
format:

```properties
VIP VIRTUAL_MAC BACKEND_IP_1,BACKEND_IP_2;VIP VIRTUAL_MAC BACKEND_IP_1
```

## Prerequisites

This code targets the legacy Floodlight-plus teaching environment included
with the original project materials. A compatible environment requires:

- Java/JDK compatible with source and target level `1.6`.
- Apache Ant.
- A Floodlight-plus checkout that supports OpenFlow 1.3.
- Mininet and Open vSwitch with OpenFlow 1.3 enabled.
- Python 2.7 for the included Mininet harness and demo web server.

## Dependency Layout

`build.xml` expects the Floodlight dependency inside this repository directory:

```text
sdn-routing-load-balancer/
|-- floodlight-plus/
|-- src/
`-- build.xml
```

Obtain the lab-compatible Floodlight-plus source separately and place it at
`./floodlight-plus/`. Apply the provided compatibility patch from the
repository root when preparing that dependency:

```bash
patch -p1 < floodlight.patch
```

For a legacy Mininet installation that does not pass an OpenFlow protocol
selection into Open vSwitch, apply `mininet.patch` to Mininet's `node.py` (or
use `fixmininet.sh` in the expected lab installation).

## Build

From the project root:

```bash
ant clean
ant
```

The build compiles this application's Java modules together with the local
Floodlight dependency and produces:

```text
FloodlightWithApps.jar
```

## Run The Controller

Choose one of the included module profiles:

| Profile | Enabled Behavior |
| --- | --- |
| `arpserver.prop` | Controller ARP support only. |
| `l3routing.prop` | ARP support and dynamic L3 routing in table `0`. |
| `loadbalancer.prop` | ARP support, load balancing in table `0`, and L3 routing in table `1`. |

Start the complete application:

```bash
java -jar FloodlightWithApps.jar -cf loadbalancer.prop
```

Leave the controller running while starting Mininet in another terminal.

## Run A Mininet Demo

`run_mininet.py` configures Open vSwitch for OpenFlow 1.3, connects to the
remote controller, advertises each host through ARP, and starts a small HTTP
server on every host.

```bash
sudo python2.7 run_mininet.py triangle
```

Available topology arguments:

| Argument | Topology |
| --- | --- |
| `single,N` | One switch with `N` hosts. |
| `linear,N` | A linear chain of `N` switch/host pairs. |
| `tree,N` | A Mininet tree of depth `N`. |
| `triangle` | Three switches in a cycle, one host on each switch. |
| `assign1` | A six-switch, ten-host multi-path demonstration topology. |

Inside the Mininet CLI, verify basic routing:

```bash
pingall
```

With a topology containing configured backend addresses, request a virtual
service repeatedly to observe backend selection:

```bash
h1 curl 10.0.100.1
h1 curl 10.0.100.1
```

Each demo web server responds with its host name, making round-robin service
selection visible from the client.

## Configuration Notes

- `loadbalancer.prop` assigns the load-balancer table as `0` and the routing
  table as `1`; their ordering is required because rewritten traffic is sent
  onward to routing.
- `l3routing.prop` runs the routing module by itself in table `0`.
- Connection rewrite rules expire after 20 seconds without matching traffic.
- Backend hosts must be discovered by Floodlight so their IP-to-MAC mapping is
  available when a new VIP connection is created.

## Scope And Limitations

- The application is written for an older Floodlight/OpenFlow 1.3 API and is
  not a drop-in module for current controller versions.
- The provided patches and Python tooling are retained for reproducibility of
  the original lab environment.
- This repository contains the application source and demonstration harness,
  not the full third-party Floodlight controller distribution.
