# SDN Routing and Load Balancer

This project implements controller-side network applications for a software-defined network built on Floodlight and OpenFlow 1.3. It combines reactive Layer 3 forwarding with a virtual-IP TCP load balancer and a Mininet harness for exercising the controller against multi-switch topologies.

## Highlights

- Computes per-host Layer 3 forwarding rules across discovered switches and links.
- Rebuilds forwarding state when hosts, switches, or links change.
- Answers ARP requests for virtual load-balancer IPs from the controller.
- Selects backend hosts for new TCP connections and installs bidirectional rewrite rules.
- Rewrites Ethernet and IPv4 fields so clients see a stable virtual service address.
- Sends TCP resets for non-SYN packets that reach a virtual IP without connection state.

## Architecture

The controller modules live under `src/edu/wisc/cs/sdn/apps`:

- `l3routing/L3Routing.java` discovers topology state, walks the reverse path to each known host, and installs OpenFlow output rules.
- `loadbalancer/LoadBalancer.java` owns the virtual-IP flow table, handles packet-in events, and installs connection-specific forwarding and address-translation rules.
- `util/ArpServer.java`, `util/Host.java`, and `util/SwitchCommands.java` provide ARP support, host metadata, and OpenFlow rule helpers.

Runtime configuration is split into:

- `arpserver.prop` for ARP-only behavior.
- `l3routing.prop` for reactive routing.
- `loadbalancer.prop` for the routing and virtual-service pipeline.

The load-balancer configuration defines two example virtual services and backend pools. The Mininet helper includes single-switch, linear, tree, triangle, and multi-switch demonstration topologies.

## Stack

- Java controller modules for Floodlight.
- OpenFlow 1.3 flow matching, instructions, and field rewrites.
- Mininet and Open vSwitch for local SDN experiments.
- Ant build integration with a local Floodlight dependency checkout.

## Running Locally

The build expects a compatible Floodlight checkout at `floodlight-plus/`. This repository keeps the application code and small compatibility patches in version control instead of vendoring the full controller dependency.

1. Place the Floodlight dependency in `floodlight-plus/`.
2. Apply `floodlight.patch` to that checkout if the dependency version needs the bundled compatibility change.
3. Build the controller jar with `ant`.
4. Start the combined routing and load-balancer modules:

```bash
java -jar FloodlightWithApps.jar -cf loadbalancer.prop
```

5. In a Mininet-capable environment, launch a test topology:

```bash
sudo python2.7 run_mininet.py triangle
```

The helper scripts and patches target the legacy Floodlight/Mininet environment used by this application. The source modules are the main portfolio artifact; the scripts are included to show how the controller was exercised end to end.
