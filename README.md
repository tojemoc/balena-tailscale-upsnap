# balena Cloudflare Mesh with UpSnap

This Balena application runs an ARM64 Cloudflare Mesh subnet router and UpSnap
on the `sk-brn-zel` Raspberry Pi 3B+ at `192.168.1.10`. LAN devices use
ordinary IP routes. They do not need Cloudflare software.

## Deployment

The Mesh service uses the official `cloudflare/mesh:2026.7.0-arm64` image. It
shares the BalenaOS host network so it can route between the Cloudflare Mesh
interface and the LAN. It receives `/dev/net/tun`, `NET_ADMIN`, and `NET_RAW`.
The named `mesh-state` volume preserves registration across container
recreation, Balena releases, and device restarts.

Create a Cloudflare Mesh node named `sk-brn-zel`. Set its connector token as
the Balena device or fleet environment variable `MESH_NODE_TOKEN`. Do not put
the token in this repository. Set the variable separately on each site; the
other repository uses the `cz-brn-trn` node's distinct token.

`SRCNAT_ENABLED` is set to `true`, Cloudflare's documented default. UpSnap
continues to use host networking, port 8090, its `usdata` volume, the
`Europe/Bratislava` timezone, the existing scan range `192.168.1.0/24`, and
the existing health check.

## Cloudflare account setup

Complete Cloudflare's [Mesh account setup](https://developers.cloudflare.com/mesh/get-started/).
Create two independent Mesh nodes and tokens:

| Node | Token environment variable | Advertised LAN routes |
| --- | --- | --- |
| `sk-brn-zel` | Site A `MESH_NODE_TOKEN` | `192.168.1.0/24`, `192.168.2.0/24` |
| `cz-brn-trn` | Site B `MESH_NODE_TOKEN` | `192.168.18.0/24` |

Use the MASQUE device tunnel protocol for both node profiles. Enable unique
Mesh IPs and allow Cloudflare One traffic to reach enrolled devices. Enable
Gateway proxying for TCP and UDP; enable ICMP proxying if ping or traceroute
diagnostics are needed. Mesh nodes must use Traffic and DNS mode.

Add each local CIDR under that node's **Networking > Mesh > node > Routes**.
In both node profiles, use Split Tunnels Include mode and route
`100.96.0.0/12` plus the opposite site's CIDRs through Cloudflare:

* `sk-brn-zel`: `100.96.0.0/12`, `192.168.18.0/24`.
* `cz-brn-trn`: `100.96.0.0/12`, `192.168.1.0/24`, `192.168.2.0/24`.

Roaming client profiles, including the iPhone profile, must include
`100.96.0.0/12` and all three LAN CIDRs. Keep the two site routes in the same
Cloudflare virtual network; these prefixes do not overlap.

See Cloudflare's [container guide](https://developers.cloudflare.com/mesh/guides/run-mesh-in-containers/),
[route guide](https://developers.cloudflare.com/mesh/features/routes/), and
[site-to-site guide](https://developers.cloudflare.com/mesh/guides/connect-sites/).

## Router routes and source NAT

Add these routes to the physical routers:

| Router | Destination | Next hop |
| --- | --- | --- |
| Site A | `192.168.18.0/24` | `192.168.1.10` |
| Site B | `192.168.1.0/24` | `192.168.18.18` |
| Site B | `192.168.2.0/24` | `192.168.18.18` |

With `SRCNAT_ENABLED=true`, forwarded traffic appears to come from the
receiving site's Mesh node LAN address (the receiving node's local interface
address). Replies return to that node without adding routes for Cloudflare's
`100.96.0.0/12` range. This is the default and keeps the router changes above
sufficient. Source NAT hides the original Mesh source address from LAN hosts.

To preserve the source Mesh address seen by a LAN host, set
`SRCNAT_ENABLED=false` in both Balena deployments and add a route for
`100.96.0.0/12` via the local Mesh node on each physical router. The destination
LAN then needs a route back through its local node. This exposes Cloudflare
Mesh addresses, not a guarantee that the original LAN endpoint address will
be preserved through Cloudflare. Test with the real traffic path before
relying on source-address based ACLs.

Balena services in host network mode share the host network namespace. Do not
add Compose `sysctls` for this service: Docker rejects network sysctls with
host networking. BalenaEngine enables IPv4 forwarding for its container
networking; confirm `net.ipv4.ip_forward` is `1` on the deployed BalenaOS
device before accepting subnet-routing tests. If it is `0`, correct forwarding
at the BalenaOS host level and verify that it survives reboot. The compose
file intentionally avoids a second host-mutating init container.

## Verify after deployment

Local checks for this change: the Compose file validates with a placeholder
token, and the pinned image tag resolves to Linux ARM64. They do not prove
Cloudflare registration or routing on either Raspberry Pi.

On each device, check service logs and run `warp-cli status` in the Mesh
container. In Cloudflare, confirm both nodes are healthy and each route points
to the correct node. Then test from real LAN devices in both directions:

1. Ping across the sites if ICMP proxying and host firewalls permit it.
2. Test a known TCP service, such as the UOS server, from both LANs.
3. Test a UDP service in both directions. Test UpSnap at `http://192.168.1.10:8090`
   and confirm its health endpoint remains healthy.
4. Recreate each Mesh container and reboot each Pi. Confirm its identity and
   routes return without re-enrolling.
5. Confirm the AP and UOS server work without Cloudflare software.

Cloudflare recommends at least 4 vCPU and 4 GB RAM for a Mesh host. The
Balena inventory reports this 64-bit Pi 3 with 962 MB RAM, below that memory
recommendation. No throughput or memory benchmark is available for this
deployment. Watch device memory, swap, CPU, and OOM events; reduce throughput
expectations if the Pi becomes constrained.

### Latency and path comparison

Record a baseline on the current Tailscale path before migration. After
migration, repeat the same tests at similar times and load, without running
Tailscale and Mesh subnet routers together in production. From each LAN, send
at least 300 pings to a stable host at the other site and save average RTT,
standard deviation (jitter), and packet loss. Run a TCP throughput test in
both directions with `iperf3` for 60 seconds. Run a controlled UDP test in both
directions and record throughput, loss, and jitter. Repeat samples and compare
the medians.

For example, run `iperf3 -s` on a test host at one site. From the other site's
test host, run `iperf3 -c <server-ip> -t 60` and
`iperf3 -c <server-ip> -t 60 -R`. Run a UDP pass with
`iperf3 -c <server-ip> -u -b 10M -t 60`, then repeat with the test roles
reversed. Choose a UDP rate below the link's expected capacity and record the
receiver's loss and jitter.

Record `warp-cli status`, `warp-cli settings`, Cloudflare device connection
details, and `warp-diag` output with each sample. Use the Cloudflare dashboard's
device connection or DEX data-center field when available to identify the
actual connected PoP. A Bratislava PoP listing does not prove that either
node uses it. Treat traceroute as supporting evidence because Mesh and
Cloudflare proxying can hide intermediate hops.

## Migration and rollback

Deploy this release independently from Site B. Before each site migration,
record the currently running Balena release and Tailscale state. Configure its
Cloudflare node and `MESH_NODE_TOKEN`, then deploy the new release. Do not
leave the old Tailscale subnet router and the new Mesh subnet router active
at the same time unless you have an isolated test design.

If cross-site checks fail after both sites migrate, use Balena's release
history to redeploy the previous release on both sites. Then verify that the
restored Tailscale subnet routes work at each site. This restores the prior
Tailscale service and UpSnap configuration. Keep the Mesh volume and token if
retrying; deleting the volume removes the saved node registration.

## Compatibility and test limits

The image is pinned to Cloudflare version `2026.7.0` and ARM64. The supplied
Balena inventory reports Site A as Raspberry Pi 3 using 64-bit OS, balenaOS
`6.1.24+rev1`, with 962 MB RAM. The physical devices, Cloudflare account,
router routes, tokens, registration persistence, protocol behavior, and
performance have not been tested from this workspace.
