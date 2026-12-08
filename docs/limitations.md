# Limitations

This page lists the known limitations and issues of the latest release (**v1.69.0-3**). It is compiled from the [release notes](releases.md); please refer to them for details and for the release in which each item was introduced or fixed. Items are marked by the platform they apply to:

* **Ixia-C**: Ixia-c software traffic and protocol engines.
* **Ixia Chassis & Appliances**: Novus and AresOne, using `keng-layer23-hw-server`.
* **UHD400**: UHD400 system.

For the feature matrix per platform, see [Supported capabilities](reference/capabilities.md).

## Traffic

* **Ixia-C**: The metric `loss` in flow metrics is not supported.
* **Ixia-C**: When flow transmit is started, transmission is restarted on any existing flows already transmitting packets.
* **Ixia-C**: Flow Tx is incremented for a flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* **UHD400**: Packets are not transmitted if `flows[i].rate.pps` is less than 50.
* **UHD400**: `values` for fields in flow packet headers can be created with a maximum of 1000 values. For larger sets of random values, use `random` instead of `values`.
* **UHD400**: L3VPN dataplane is not supported.
* **UHD400**: When MPLS headers are used in flows, the UDP and TCP checksums are always zero. This can cause failures for tunneling use-cases such as UDP over IPv6.
* `values`, `increment` and `decrement` patterns are not supported for `rsvp` packet header fields, and for `snmpv2c` fields within the same flow.
* Tracking should not be enabled on a flow whose packets are meant to be consumed by the device under test.

## Flow tracking

* **Ixia-C**: Ingress tracking (`metric_tags`) is limited to a total of 12 tracking bits per Rx port. This includes the bits needed for flow tracking itself (for example, 2 flows need 1 bit, 4 flows need 2 bits). The sum of `metric_tag.length` and the flow tracking bits must not exceed 12.
* **Ixia-C**: A maximum of two tracking fields can be configured across the set of flows that share the same Rx port.
* **Ixia Chassis & Appliances**: Ingress tracking supports a maximum of 12 combined tracking bits (including flow tracking), and the full length of the field being tracked must be provided. Tracking on partial bits of a field is not supported.
* Ingress and egress tracking cannot be enabled together.
* **UHD400**: Egress tracking is limited to a maximum of 10 tracking bits, on the last 10 bits of a header field (the first 5 bits are also supported for IPv4 src/dst). Only a single flow is supported when egress tracking is enabled, except when tracking on `vlan.priority`, `ipv4.precedence` or `ipv6.traffic_class`.
* **UHD400**: Egress tracking on the MPLS label header is not supported.
* **Ixia Chassis & Appliances**: `tx_l1_rate_bps` and `rx_l1_rate_bps` in `flow_metrics` are not available through gNMI.

## Protocols

* **Ixia Chassis & Appliances**: `StartProtocols` / `set_control_state.protocol.all.start` can get stuck until all DHCPv4/v6 clients have received their leased IPv4/v6 addresses from the DHCPv4/v6 server or relay agent. This can result in a `"context deadline exceeded"` error in the test program.
* MPLS over UDP with DTLS is not supported.
* Test ports and the DUT must be time-synced to the same source if link state change timestamps (`port_metrics[i].last_change`) need to be correlated.

## Operations

* **Ixia Chassis & Appliances**: If the `keng-layer23-hw-server` version is upgraded or downgraded, the ports used from this container must be rebooted once before running tests.

## General

The following limits were documented for earlier releases and are not covered by the recent release notes. Please verify them for your deployment:

* Size of the packet must be greater than or equal to 64 bytes.
* A maximum of `4` increment, decrement and values patterns are supported per flow.
* A maximum of `500K` list entries are supported per list pattern, per flow.
* A maximum of `256 flows` for a given tx-rx port pair is supported.
