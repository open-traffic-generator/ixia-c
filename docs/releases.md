# Ixia-c Release Notes and Version Compatibility

## Release  v1.73.0-12 (Latest)
> 21st December, 2026

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.73.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.73.0/artifacts/openapi.yaml)         |
| snappi                        | [1.73.0](https://pypi.org/project/snappi/1.73.0)        |
| gosnappi                      | [1.73.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.73.0)        |
| keng-controller               | [1.73.0-12](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.921](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.556](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.73.0-6](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.4.5](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.73.4](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.73.0-12](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |
| <b>ARM64</b>                                  |
| keng-controller-arm64         | [1.73.0-12](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller-arm64)    |
| ixia-c-traffic-engine-arm64   | [1.8.0.921](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine-arm64)       |


### Release Feature(s):
* <b><i>Keng-Controller & OTG-gNMI-Server</i></b>: go version is now upgraded to `v1.27.4`.

* <b><i>Keng-Controller & OTG-gNMI-Server</i></b>: The docker base image is upgraded to `debian:13.8-slim`.

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>:: Support is now added for IxOS `26.6` on chassis.

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for Label Distribution Protocol emulation for IPv4. [details](https://github.com/open-traffic-generator/models/pull/497)
    ```go
        ldp := d2.Ldp().
            SetName("d2.ldp").
            SetLsrId("2.2.2.2").
            SetKeepaliveHoldTime(90).
            SetKeepaliveInterval(30)
        ldp.GracefulRestart()

        ldpIf := ldp.Ipv4Interfaces().Add().
            SetName("d2.ldp.if").
            SetIpv4Name(d2Ip.Name()).
            SetHelloInterval(5).
            SetHelloHoldTime(15)
        ldpIf.Authentication().SetMd5("ldp-key-1")

        // 10 Prefix FECs 100.1.0.0/24 ... 100.1.9.0/24 with labels 16000 ... 16009
        fec := ldp.Ipv4FecRanges().Add().SetName("d2.ldp.fec.pe")
        fec.Addresses().Add().SetAddress("100.1.0.0").SetPrefix(24).SetCount(10).SetStep(1)
        fec.Label().Increment().SetStart(16000)
    ```

    - For creating flows to LDP endpoints, `append_config.flows` should be used to dynamically configure the flow after the LDP label bindings have been negotiated and have been retrieved via `get_states`.
        ```go
            ca := gosnappi.NewConfigAppend()
            f1 := ca.ConfigAppendList().Add().Flows().Add()
            ...
            f1.SetName("ldpFlow").
                TxRx().Device().
                SetTxNames([]string{"ldpTxFec"}).
                SetRxNames([]string{"ldpRxFec"})
            f1Eth := f1.Packet().Add().Ethernet()
            ...
            f1Transport := f1.Packet().Add().Mpls()
            f1Transport.Label().SetValue(ldpLabel) // retreived using get_states for LDP
            f1Ip := f1.Packet().Add().Ipv4()
            f1Ip.Src().SetValue("100.1.0.1")
            f1Ip.Dst().SetValue("200.1.0.1")
        ```

    - gNMI support added for LDP `get_metrics` & `get_states`. [details](https://github.com/open-traffic-generator/models-yang/pull/59)
        ```
            ldp-routers/ldp-router[name=*]/state/counters

            ldp-routers/ldp-router[name=*]/state/label-binding-database/ipv4-bindings
        ```

* <b><i>Ixia-C</i></b>: Support for `flows[i].​packet[j].igmpv2` is added. [details](https://github.com/open-traffic-generator/models/pull/506)
    ```go
        eth := f.Packet().Add().Ethernet()
        eth.Src().SetValue("00:01:01:00:01:01")
        eth.Dst().SetValue("01:00:5e:00:00:01")      // 01:00:5e + low 23 bits of 224.0.0.1

        ip := f.Packet().Add().Ipv4()
        ip.Src().SetValue("10.0.0.1")
        ip.Dst().SetValue("224.0.0.1")               // all-systems
        ip.TimeToLive().SetValue(1)                  // IGMP is link-local
        ip.Priority().Raw().SetValue(0xc0)           // Internetwork Control (ToS 0xc0)
        ip.Options().Add().RouterAlert()             // RFC 2113

        igmp := f.Packet().Add().Igmpv2()
        igmp.Type().SetValue(17)                     // Membership Query
        igmp.MaxResponseTime().SetValue(100)         // 10 seconds (the default)
        igmp.GroupAddress().SetValue("0.0.0.0")      // general query (the default)
    ```

* <b><i>Ixia-C</i></b>: Support for `flows[i].​packet[j].igmpv3` is added. [details](https://github.com/open-traffic-generator/models/pull/508)
    ```go
        eth := f.Packet().Add().Ethernet()
        eth.Src().SetValue("00:01:01:00:01:01")
        eth.Dst().SetValue("01:00:5e:00:00:01")      // 01:00:5e + low 23 bits of 224.0.0.1

        ip := f.Packet().Add().Ipv4()
        ip.Src().SetValue("10.0.0.1")
        ip.Dst().SetValue("224.0.0.1")               // all-systems
        ip.TimeToLive().SetValue(1)                  // IGMP is link-local
        ip.Priority().Raw().SetValue(0xc0)           // Internetwork Control (ToS 0xc0)
        ip.Options().Add().RouterAlert()             // RFC 2113

        q := f.Packet().Add().Igmpv3().MembershipQuery()   // type 17 is the default
        q.MaxRespCode().SetValue(100)                // 10 seconds (the default)
        q.Qrv().SetValue(2)                          // robustness variable 2 (the default)
        q.Qqic().SetValue(125)                       // query interval 125 seconds (the default)
    ```

* <b><i>Ixia-C</i></b>: Support for `flows[i].​packet[j].igmpv1` is also added similar to other variants.

* <b><i>Ixia-C</i></b>: Support added for CFM packet header for `op_code` of type `ccm`, `lbm` and `lbr` in flows. [details](https://github.com/open-traffic-generator/models/pull/468)
  - User can configure CCM message using following snippet,
    ```go
        flow1.Packet().Add().Ethenet()
        cfmPdu := flow1.Packet().Add().Cfm()
        ...
        cfmPdu.SetMdLevel(0)
        ccm := cfmPdu.OpCode().Ccm()
        ...
        ccm.MaEndpointIdentifier().SetValue(1000)
        cfm := ccm.EthernetOamProtocol().Cfm()
        cfm.MdName().SetCharStr("testdomain")
        cfm.ShortMaName().SetCharStr("test")
    ```
  - User can configure LBM message using following snippet,
    ```go
      flow2.Packet().Add().Ethenet()
      cfmPdu := flow2.Packet().Add().Cfm()
      cfmPdu.SetMdLevel(0)
      lbm := cfm.OpCode().Lbm()
      lbm.TransactionId().SetValue(100)
    ```

* <b><i>Ixia-C</i></b>: Support for `flows[i].​packet[j].cfm.op_code=dmm` (Delay Measurement Message) and `flows[i].​packet[j].cfm.op_code=dmr` (Delay Measurement Reply) is added. [details](https://github.com/open-traffic-generator/models/pull/504)

    ```go
        eth := f.Packet().Add().Ethernet() 
        eth.Src().SetValue("00:00:00:00:01:01") // local MEP 
        eth.Dst().SetValue("00:00:00:00:02:01") // peer MEP, unicast 
        eth.EtherType().SetValue(0x8902) // CFM / Y.1731 OAM 

        cfm := f.Packet().Add().Cfm() 
        cfm.SetMdLevel(5) // MEG level (MEL) 

        dmm := cfm.OpCode().Dmm() // OpCode 47, TLV Offset 32 
        dmm.TxTimestampF().SetValue(1 << 32 + 500000000) // 1 s + 500000000 ns = 1.5 s 
    ```

* <b><i>Ixia-C</i></b>: Support for `flows[i].​packet[j].cfm.op_code=exr` (Experimental OAM Message) and `flows[i].​packet[j].cfm.op_code=exm` (Experimental OAM Reply) is added. [details](https://github.com/open-traffic-generator/models/pull/512)

    ```go
        eth := f.Packet().Add().Ethernet()
        eth.Src().SetValue("00:00:00:00:01:01")
        eth.Dst().SetValue("00:00:00:00:02:01")
        eth.EtherType().SetValue(0x8902)

        cfm := f.Packet().Add().Cfm()
        cfm.SetMdLevel(5)

        exm := cfm.OpCode().Exm()          // OpCode 49
        exm.Oui().SetValue(0x001AC5)       // Keysight OUI 00-1A-C5
        exm.SubOpcode().SetValue(1)        // operation within the OUI's namespace
        exm.Data().SetRawData("abcdabcd")  // 4 raw octets right after Sub-OpCode, no TLV framing
    ```

* <b><i>Ixia-C</i></b>: Support for `flows[i].​packet[j].cfm.op_code=slm` (Synthetic Loss Message) and `flows[i].​packet[j].cfm.op_code=slr` (Synthetic Loss Reply) is added. [details](https://github.com/open-traffic-generator/models/pull/512)

    ```go
        eth := f.Packet().Add().Ethernet()
        eth.Src().SetValue("00:00:00:00:01:01") // local MEP
        eth.Dst().SetValue("00:00:00:00:02:01") // peer MEP, unicast
        eth.EtherType().SetValue(0x8902)        // CFM / Y.1731 OAM

        cfm := f.Packet().Add().Cfm()
        cfm.SetMdLevel(5) // MEG level (MEL)

        slm := cfm.OpCode().Slm()        // OpCode 55, TLV Offset 16
        slm.SrcMepId().SetValue(7)       // originating MEP ID (1-8191)
        slm.TestId().SetValue(0x1001)   // identifies this SL session
        slm.TxFcf().SetValue(1)              // first SLM of the session
    ```

* <b><i>Ixia-C</i></b>: Support for `flows[i].​packet[j].​icmpv6.​neighbor_solicitation` is added. [details](https://github.com/open-traffic-generator/models/pull/502)
    ```go
        eth := f.Packet().Add().Ethernet()
        eth.Src().SetValue("00:01:01:00:01:02")
        eth.Dst().SetValue("33:33:ff:00:00:05")  // Multicast MAC matching ipv6.dst

        ip := f.Packet().Add().Ipv6()
        ip.Src().SetValue("2001:db8::1")
        ip.Dst().SetValue("ff02::1:ff00:5")     
        ip.HopLimit().SetValue(255)

        ns := f.Packet().Add().Icmpv6().
            NeighborSolicitation()
        ns.TargetAddress().SetValue("2001:db8::5")
        ns.Options().Add().SourceLinkLayerAddress().
            LinkLayerAddress().
            SetValue("00:01:01:00:01:02")
    ```

### Bug Fix(s):
* <b><i>Keng-Operator</i></b>: Issue is fixed where OTG pods could not start in topologies with a very large number(roughly 900 or more) of Kubernetes Services, so the topology could not be deployed.

* <b><i>Ixia Chassis & Appliances(Novus)</i></b>: Issue is fixed where `GetCapture` fails with `"Maximum capture size per port exceeded(30)"`. Now upto 500 MB of capture bytes can be retrieved without any issues.

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where BGPv6 peers advertise Extended Next-Hop Encoding capability even when `extended_next_hop_encoding` is false.

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Attempted fix is included for issue where `get_metrics` sometimes hangs for Egress-tracking resulting in context deadline errors and subsequent APIs fail with the error KENG `"Processing of previous API in keng-layer23-hw-server still in progress"`.

* <b><i>Ixia-C & UHD400</i></b>: Issue is fixed where neighbor discovery would fail for IPv6 interfaces for the link-local gateway address.

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 


## Release  v1.69.0-3
> 7th December, 2026

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.69.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.69.0/artifacts/openapi.yaml)         |
| snappi                        | [1.69.0](https://pypi.org/project/snappi/1.69.0)        |
| gosnappi                      | [1.69.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.69.0)        |
| keng-controller               | [1.69.0-3](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.921](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.551](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.69.0-2](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.4.4](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.69.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.69.0-3](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |
| <b>ARM64</b>                                  |
| keng-controller-arm64         | [1.69.0-3](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller-arm64)    |
| ixia-c-traffic-engine-arm64   | [1.8.0.921](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine-arm64)       |


### Release Feature(s):
* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne) & UHD400</i></b>: gNMI support added for BGP/BGP+ L3VPN routes `get_states`. [details](https://github.com/open-traffic-generator/models-yang/pull/58)
    
    ```
        bgp-peers/bgp-peer[name=*]/ipv4-mpls-vpn-unicast-prefixes/ipv4-mpls-vpn-unicast-prefix[ipv4-mpls-vpn-unicast-prefixes_type=MATCHED_VRF_ROUTES]/matched_vrf_routes/vrf[name=*]/state

        bgp-peers/bgp-peer[name=*]/ipv6-mpls-vpn-unicast-prefixes/ipv6-mpls-vpn-unicast-prefix[ipv6-mpls-vpn-unicast-prefixes_type=MATCHED_VRF_ROUTES]/matched_vrf_routes/vrf[name=*]/state
    ```

    Note: 
    - Other attributes are exposed in the similar manner as for `unicast-ipv4/v6-prefixes`.
    - `featureprofiles` users needs to sync to latest otherwise retrieval of OTG BGP/BGP+ state using gNMI might give incorrect results.

* <b><i>Ixia-C & UHD400</i></b>: Support added for L3VPN including v4 & v6 routes over BGP/BGP+ peers. This includes support of `get_states` for inspecting received L3VPN v4/v6 routes. [details](https://github.com/open-traffic-generator/models/pull/494)
    ```go
        bgpPeer := bgpIpv4Interface.Peers().Add().SetAsNumber(1111).
                        SetAsType(gosnappi.BgpV4PeerAsType.IBGP).
                        SetPeerAddress("20.20.20.2").
                        SetName("bgpPeer")
        bgpPeer.Capability().SetIpv4MplsVpn(true)
        bgpPeer.LearnedInformationFilter().​SetIpv4VpnUnicastPrefix(true) // similar for ipv6 prefixes

        // BGP/MPLS L3VPN VRF
        bgpVrf := bgpPeer.L3VpnVrfs().Add().SetName("VPN_A")
        bgpVrf.RouteTargetExport().Add().SetRtType(gosnappi.BgpRouteTargetRtType.AS_2OCTET).
            SetRtValue("65000:999")
        bgpVrf.RouteTargetImport().Add().SetRtType(gosnappi.BgpRouteTargetRtType.AS_2OCTET).
            SetRtValue("65000:999")

        bgpVrfRoute := bgpVrf.V4Routes().Add().SetName("bgpvpnv4route")
        bgpVrfRoute.RouteDistinguisher().SetRdType(gosnappi.BgpRouteDistinguisherRdType.AS_2OCTET).
            SetRdValue("65000:100")
        bgpVrfRRAddr := bgpVrfRoute.Addresses().Add().SetAddress("40.40.40.0").SetPrefix(24)
        bgpVrfRoute.MplsLabels().SetStart(1000).SetMax(1000).SetStep(1)

    ```
    - Traffic for creating flows from VPN endpoints `append_config.flows` should be used to dynamically configure the flow after the VPN prefixes have been negotiated and have been retrieved via `get_states`.
        
        Note: L3VPN dataplane is unsupported for UHD400.
    ```go
        ca := gosnappi.NewConfigAppend()
        f1 := ca.ConfigAppendList().Add().Flows().Add()
        ...
        f1.SetName("p2 -> p3").
            TxRx().Device().
            SetTxNames([]string{"bgpVrfRoute"}).
            SetRxNames([]string{"bgpVrfRouteDst"})
        f1Eth := f1.Packet().Add().Ethernet()
        ...
        f1Transport := f1.Packet().Add().Mpls()
        f1Transport.Label().SetValue(transportLabel) // the transport label, e.g. statically configured for SR 
                                                     // or retreived using get_states for RSVP-TE
        f1Transport.BottomOfStack().SetValue(0)
        f1Vpn := f1.Packet().Add().Mpls()
        f1Vpn.Label().SetValue(peLabel) // PE's advertised VPN label, retrieved using get_states
        f1Ip := f1.Packet().Add().Ipv4()
        f1Ip.Src().SetValue("40.40.40.0")
        f1Ip.Dst().SetValue("50.50.50.0")
    ```
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support for `flows[i].​packet[j].igmpv2` is added. [details](https://github.com/open-traffic-generator/models/pull/506)
    ```go
        eth := f.Packet().Add().Ethernet()
        eth.Src().SetValue("00:01:01:00:01:01")
        eth.Dst().SetValue("01:00:5e:00:00:01")      // 01:00:5e + low 23 bits of 224.0.0.1

        ip := f.Packet().Add().Ipv4()
        ip.Src().SetValue("10.0.0.1")
        ip.Dst().SetValue("224.0.0.1")               // all-systems
        ip.TimeToLive().SetValue(1)                  // IGMP is link-local
        ip.Priority().Raw().SetValue(0xc0)           // Internetwork Control (ToS 0xc0)
        ip.Options().Add().RouterAlert()             // RFC 2113

        igmp := f.Packet().Add().Igmpv2()
        igmp.Type().SetValue(17)                     // Membership Query
        igmp.MaxResponseTime().SetValue(100)         // 10 seconds (the default)
        igmp.GroupAddress().SetValue("0.0.0.0")      // general query (the default)
    ```

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support for `flows[i].​packet[j].igmpv3` is added. [details](https://github.com/open-traffic-generator/models/pull/508)
    ```go
        eth := f.Packet().Add().Ethernet()
        eth.Src().SetValue("00:01:01:00:01:01")
        eth.Dst().SetValue("01:00:5e:00:00:01")      // 01:00:5e + low 23 bits of 224.0.0.1

        ip := f.Packet().Add().Ipv4()
        ip.Src().SetValue("10.0.0.1")
        ip.Dst().SetValue("224.0.0.1")               // all-systems
        ip.TimeToLive().SetValue(1)                  // IGMP is link-local
        ip.Priority().Raw().SetValue(0xc0)           // Internetwork Control (ToS 0xc0)
        ip.Options().Add().RouterAlert()             // RFC 2113

        q := f.Packet().Add().Igmpv3().MembershipQuery()   // type 17 is the default
        q.MaxRespCode().SetValue(100)                // 10 seconds (the default)
        q.Qrv().SetValue(2)                          // robustness variable 2 (the default)
        q.Qqic().SetValue(125)                       // query interval 125 seconds (the default)
    ```

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support for `flows[i].​packet[j].cfm.op_code=dmm` (Delay Measurement Message) and `flows[i].​packet[j].cfm.op_code=dmr` (Delay Measurement Reply) is added. [details](https://github.com/open-traffic-generator/models/pull/504)

    ```go
        eth := f.Packet().Add().Ethernet() 
        eth.Src().SetValue("00:00:00:00:01:01") // local MEP 
        eth.Dst().SetValue("00:00:00:00:02:01") // peer MEP, unicast 
        eth.EtherType().SetValue(0x8902) // CFM / Y.1731 OAM 

        cfm := f.Packet().Add().Cfm() 
        cfm.SetMdLevel(5) // MEG level (MEL) 

        dmm := cfm.OpCode().Dmm() // OpCode 47, TLV Offset 32 
        dmm.TxTimestampF().SetValue(1 << 32 + 500000000) // 1 s + 500000000 ns = 1.5 s 
    ```

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support for `flows[i].​packet[j].cfm.op_code=exr` (Experimental OAM Message) and `flows[i].​packet[j].cfm.op_code=exm` (Experimental OAM Reply) is added. [details](https://github.com/open-traffic-generator/models/pull/512)

    ```go
        eth := f.Packet().Add().Ethernet()
        eth.Src().SetValue("00:00:00:00:01:01")
        eth.Dst().SetValue("00:00:00:00:02:01")
        eth.EtherType().SetValue(0x8902)

        cfm := f.Packet().Add().Cfm()
        cfm.SetMdLevel(5)

        exm := cfm.OpCode().Exm()          // OpCode 49
        exm.Oui().SetValue(0x001AC5)       // Keysight OUI 00-1A-C5
        exm.SubOpcode().SetValue(1)        // operation within the OUI's namespace
        exm.Data().SetRawData("abcdabcd")  // 4 raw octets right after Sub-OpCode, no TLV framing
    ```

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support for `flows[i].​packet[j].cfm.op_code=slm` (Synthetic Loss Message) and `flows[i].​packet[j].cfm.op_code=slr` (Synthetic Loss Reply) is added. [details](https://github.com/open-traffic-generator/models/pull/512)

    ```go
        eth := f.Packet().Add().Ethernet()
        eth.Src().SetValue("00:00:00:00:01:01") // local MEP
        eth.Dst().SetValue("00:00:00:00:02:01") // peer MEP, unicast
        eth.EtherType().SetValue(0x8902)        // CFM / Y.1731 OAM

        cfm := f.Packet().Add().Cfm()
        cfm.SetMdLevel(5) // MEG level (MEL)

        slm := cfm.OpCode().Slm()        // OpCode 55, TLV Offset 16
        slm.SrcMepId().SetValue(7)       // originating MEP ID (1-8191)
        slm.TestId().SetValue(0x1001)   // identifies this SL session
        slm.TxFcf().SetValue(1)              // first SLM of the session
    ```

### Bug Fix(s):
* <b><i>Ixia Chassis & Appliances(Novus)</i></b>: Issue is fixed where ports stays in `"active capture ports"` count after the owning session releases it (ClearOwnership), causing error `"exceed maximum active capture ports per card"` for later sessions. This was seen on cards such as Novus MAZ-QC08F where the number of ports on which capture can be initiated simultaneously for a resource group is lesser than the number of ports in the resource group.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where for config with large number of emulated interfaces e.g. 2000, `get_states` requests sometimes appreared to get stuck and fails with `"context deadline exceeded"` and subsequent API calls, return the error `"Processing of previous API in keng-layer23-hw-server still in progress. Cannot execute current API"`. 
* <b><i>Ixia-C</i></b>: Issue is fixed where for deployments with large number of protocol-engine pods e.g. in a multinode KNE topology, the pods failed to boot and enter a permanent CrashLoopBackOff, causing topology creation to timeout.
* <b><i>Ixia-C</i></b>: Issue is fixed where `set_config` with large number of flows intermittently fails with error `"reading from server: EOF"` and the controller exits with `"fatal error: concurrent map writes"`.


### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 

## Release  v1.65.0-1
> 23rd November, 2026

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.65.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.65.0/artifacts/openapi.yaml)         |
| snappi                        | [1.65.0](https://pypi.org/project/snappi/1.65.0)        |
| gosnappi                      | [1.65.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.65.0)        |
| keng-controller               | [1.65.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.921](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.545](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.65.0-2](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.4.4](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.65.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.65.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |
| <b>ARM64</b>                                  |
| keng-controller-arm64         | [1.65.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller-arm64)    |
| ixia-c-traffic-engine-arm64   | [1.8.0.563](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine-arm64)       |


### Release Feature(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for L3VPN including v4 & v6 routes over BGP/BGP+ peers. This includes support of `get_states` for inspecting received L3VPN v4/v6 routes. [details](https://github.com/open-traffic-generator/models/pull/494)
    ```go
        bgpPeer := bgpIpv4Interface.Peers().Add().SetAsNumber(1111).
                        SetAsType(gosnappi.BgpV4PeerAsType.IBGP).
                        SetPeerAddress("20.20.20.2").
                        SetName("bgpPeer")
        bgpPeer.Capability().SetIpv4MplsVpn(true)
        bgpPeer.LearnedInformationFilter().​SetIpv4VpnUnicastPrefix(true) // similar for ipv6 prefixes

        // BGP/MPLS L3VPN VRF
        bgpVrf := bgpPeer.L3VpnVrfs().Add().SetName("VPN_A")
        bgpVrf.RouteTargetExport().Add().SetRtType(gosnappi.BgpRouteTargetRtType.AS_2OCTET).
            SetRtValue("65000:999")
        bgpVrf.RouteTargetImport().Add().SetRtType(gosnappi.BgpRouteTargetRtType.AS_2OCTET).
            SetRtValue("65000:999")

        bgpVrfRoute := bgpVrf.V4Routes().Add().SetName("bgpvpnv4route")
        bgpVrfRoute.RouteDistinguisher().SetRdType(gosnappi.BgpRouteDistinguisherRdType.AS_2OCTET).
            SetRdValue("65000:100")
        bgpVrfRRAddr := bgpVrfRoute.Addresses().Add().SetAddress("40.40.40.0").SetPrefix(24)
        bgpVrfRoute.MplsLabels().SetStart(1000).SetMax(1000).SetStep(1)

    ```
        Note: gNMI support for L3VPN prefixes in `get_states` will be available in a subsequent release.
    - Traffic for creating flows from VPN endpoints `append_config.flows` should be used to dynamically configure the flow after the VPN prefixes have been negotiated and have been retrieved via `get_states`.
    ```go
        ca := gosnappi.NewConfigAppend()
        f1 := ca.ConfigAppendList().Add().Flows().Add()
        ...
        f1.SetName("p2 -> p3").
            TxRx().Device().
            SetTxNames([]string{"bgpVrfRoute"}).
            SetRxNames([]string{"bgpVrfRouteDst"})
        f1Eth := f1.Packet().Add().Ethernet()
        ...
        f1Transport := f1.Packet().Add().Mpls()
        f1Transport.Label().SetValue(transportLabel) // the transport label, e.g. statically configured for SR 
                                                     // or retreived using get_states for RSVP-TE
        f1Transport.BottomOfStack().SetValue(0)
        f1Vpn := f1.Packet().Add().Mpls()
        f1Vpn.Label().SetValue(peLabel) // PE's advertised VPN label, retrieved using get_states
        f1Ip := f1.Packet().Add().Ipv4()
        f1Ip.Src().SetValue("40.40.40.0")
        f1Ip.Dst().SetValue("50.50.50.0")
    ```
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support for `flows[i].​packet[j].​icmpv6.​neighbor_solicitation` is added. [details](https://github.com/open-traffic-generator/models/pull/502)
    ```go
        eth := f.Packet().Add().Ethernet()
        eth.Src().SetValue("00:01:01:00:01:02")
        eth.Dst().SetValue("33:33:ff:00:00:05")  // Multicast MAC matching ipv6.dst

        ip := f.Packet().Add().Ipv6()
        ip.Src().SetValue("2001:db8::1")
        ip.Dst().SetValue("ff02::1:ff00:5")     
        ip.HopLimit().SetValue(255)

        ns := f.Packet().Add().Icmpv6().
            NeighborSolicitation()
        ns.TargetAddress().SetValue("2001:db8::5")
        ns.Options().Add().SourceLinkLayerAddress().
            LinkLayerAddress().
            SetValue("00:01:01:00:01:02")
    ```
* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `flows[i].​packet[j].​ipv6_extension_header.​routing.​segment_routing.​segment_list` now allows specification of an empty array.
* <b><i>Ixia-C</i></b>: `flows[i].metrics.latency.mode=store_forward` is now accepted.
* <b><i>Ixia-C</i></b>: Support added for `layer1[i].speed=speed_800_gbps`.

### Bug Fix(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where `set_control_state.protocol.all.state=start` was failing with error `"Error occurred while starting protocol on protocol ports: DOD failed ..."`.
* <b><i>Ixia-C</i></b>: Issue is fixed where `ixia-c-traffic-engine` container when started with `OPT_NO_PINNING` enabled crashes on startup (CrashLoopBackOff) when the host has more than 128 vCPUs with error in logs `"EAL: invalid parameter for --lcores"`.
    Note: This is verified upto 224 vCPUs enabled setup.
* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne) & UHD400</i></b>: Issue is fixed where `flows[i].packet[j].ipv4.fragment_offset` was not accepting values greater than 31. It now supports maximum value of 8191.

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 

## Release  v1.62.0-7
> 13th November, 2026

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.62.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.62.0/artifacts/openapi.yaml)         |
| snappi                        | [1.62.0](https://pypi.org/project/snappi/1.62.0)        |
| gosnappi                      | [1.62.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.62.0)        |
| keng-controller               | [1.62.0-7](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.544](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.542](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.62.0-4](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.4.4](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.62.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.62.0-7](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |
| <b>ARM64</b>                                  |
| keng-controller-arm64         | [1.62.0-7](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller-arm64)    |
| ixia-c-traffic-engine-arm64   | [1.8.0.563](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine-arm64)       |


### Bug Fix(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: An error is now properly returned when `set_config` fails to clear port ownership due to a disconnected chassis connection, enabling the caller to implement corrective measures.

* <b><i>Ixia-C & UHD400</i></b>: `get_states` now returns IPv6 neighbor addresses in the same format as configured gateway addresses, fixing comparison failures caused by format inconsistency (e.g., compressed vs. expanded notation).

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `set_control_state.traffic.flow_transmit.state=start` now works correctly with MACsec-enabled device endpoints (previously failed with error <i>"Unable to resolve the destination MAC address ..."</i>).

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 


## Release  v1.62.0-1 (Latest)
> 15th October, 2026

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.62.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.62.0/artifacts/openapi.yaml)         |
| snappi                        | [1.62.0](https://pypi.org/project/snappi/1.62.0)        |
| gosnappi                      | [1.62.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.62.0)        |
| keng-controller               | [1.62.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.544](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.537](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.62.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.4.4](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.62.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.62.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |
| <b>ARM64</b>                                  |
| keng-controller-arm64         | [1.62.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller-arm64)    |
| ixia-c-traffic-engine-arm64   | [1.8.0.563](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine-arm64)       |


### Release Feature(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for OSPFv2 Segment Routing for Emulated and Simulated OSPFv2 Routers.
    - To configure OSPFv2 Segment Routing at router level, use the following snippet.
    ```go
        sr := ospf.SegmentRouting()
        sr.SetAlgorithms([]uint32{0})
        sr.SrgbRanges().Add().SetStartingSid(16000).SetRange(8000)
        sr.SrlbRanges().Add().SetStartingSid(15000).SetRange(1000)

        // Configure Node SID as per below snippet.
        routes := ospf.V4Routes().Add().SetName("node_sid_route")
        routes.Addresses().Add().
          SetAddress("1.1.1.1").
          SetPrefix(32)
        routes.RouteOrigin().IntraArea().Flags().
          SetNFlag(true).
          SetAFlag(false)

        routes.PrefixSids().Add().
          SetSidIndices([]uint32{1}).
          SetNpFlag(true).
          SetMFlag(false).
          SetEFlag(false).
          SetAlgorithm(0)​
    ```
  
    - To configure Adjacency-SID under `devices[i].ospfv2.interfaces[i].adjacency_sids[j]` use the following snippet.
    ```go
        ospfIntf.AdjacencySids().Add().
          SetSidIndices([]uint32{401}).
          SetBFlag(false).
          SetGFlag(false).
          SetPFlag(true).
          SetWeight(10)​
    ```

    - To configure OSPFv2 routes with Prefix SIDs, use the following snippet.
      ```go
        srRoutes := ospf.V4Routes().Add().SetName("sr_routes")
        srRoutes.Addresses().Add().
          SetAddress("10.10.10.0").
          SetPrefix(24).
          SetCount(1000)
        srRoutes.PrefixSids().Add().
          SetSidIndices([]uint32{100}).
          SetNpFlag(true).
          SetAlgorithm(0)
      ```

    - To configure traffic using Segment Routing MPLS Labels use the following snippet.
    ```go
        eth := flow.Packet().Add().Ethernet()​
        eth.Src().SetValue(ethIntf.Mac())​
        eth.Dst().Auto()​
        mpls := flow.Packet().Add().Mpls()​
        mpls.Label().SetValue(uint32(16002))​ // Set the Segment Routing MPLS Label to which traffic has to be steered.​
        ip := flow.Packet().Add().Ipv4()
        ip.Src().SetValue("10.10.10.1")
        ip.Dst().SetValue("11.11.11.1")
    ```
  
    Note: gNMI support will be available in later releases for `get_states` enhancements.

* <b><i>gosnappi</i></b>: gosnappi `>=v1.62.0` requires go version `>=1.26`.

### Bug Fix(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: An attempted fix is included for the issue where `set_control_state.traffic.flow_transmit.state=start` was returning error `"Sequence contained null element (Parameter 'values')"`.
* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne) & UHD400</i></b>: Issue is fixed where two ports with identical locations were being incorrectly accepted. This will now return an error that duplicate port locations are not allowed.

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.


## Release  v1.61.0-15 
> 15th September, 2026

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.61.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.61.0/artifacts/openapi.yaml)         |
| snappi                        | [1.61.0](https://pypi.org/project/snappi/1.61.0)        |
| gosnappi                      | [1.61.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.61.0)        |
| keng-controller               | [1.61.0-15](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.544](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.536](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.61.0-9](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.4.0](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.61.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.61.0-15](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |
| <b>ARM64</b>                                  |
| keng-controller-arm64         | [1.61.0-15](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller-arm64)    |
| ixia-c-traffic-engine-arm64   | [1.8.0.563](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine-arm64)       |


### Release Feature(s):
* <b><i>Ixia Chassis & Appliances(AresOne-P)</i></b>: Support added for Macsec & Static Key over LAG & devices.
  ```go
      // 32 hex = 128-bit SAK
	sakA := "AABBCCDDEEFF00112233445566778899"
	sakB := "00112233445566778899AABBCCDDEEFF"
	ssci := "00000001"
	salt := "123456789ABCDEF012345678" // 16-byte salt for XPN; begin for AES-128
	
    // macsec interface
	secy1 := d1.Macsec().EthernetInterfaces().Add().SetEthName(d1Eth.Name()).SecureEntity().SetName("Macsec-1")
	enc1 := secy1.DataPlane().Encapsulation()
	enc1.CryptoEngine().EncryptDecrypt().HardwareAcceleration().InlineCrypto()
	enc1.Tx().SetIncludeSci(true)

     //macsec static-key configuration
	sk1 := secy1.KeyGenerationProtocol().StaticKey()
	sk1.SetCipherSuite(gosnappi.SecureEntityStaticKeyCipherSuite.GCM_AES_128)
	tx1 := sk1.Tx().SecureChannels().Add().SetSystemId(d1Eth.Mac()).SetPortId(1)
	tx1.Saks().Add().SetSak(sakA).SetSsci(ssci).SetSalt(salt)
           rx1 := sk1.Rx().SecureChannels().Add().SetDutSciSystemId("00:00:22:02:02:02").SetDutSciPortId(1)
	rx1.Saks().Add().SetSak(sakB).SetSsci(ssci).SetSalt(salt)
  ```

  <b><i>Notes</i></b>:
    - This feature is supported only on the AresOne-P load module. 
        - For LAG, the supported mode is RG mode = “4 x 100GE_MACSEC”.
        - For devices, it is supported in all fan-out MACsec modes.
    - IxOS version 26.1.2605.1 0.HF002490 must be installed on the chassis which is a hot fix build over IxOS 26.1.EA release.
    - To see decrypted packets, Keysight specific wireshark should be used, which can be download from: [version: 3.2.6.345](https://downloads.ixiacom.com/support/downloads_and_updates/public/IxNetwork/26.0.0/26.0.2601.6/wireshark.exe)
    - If an issue is encountered during Macsec testing on this hardware which is not resolved after rebooting the ports, it might be required to switch the ports to non-macsec mode and back to macsec mode for the ports to become usable again.
      - This can be done through WebUI or using RestAPI calls to the chassis.


### Bug Fix(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where `get_metrics/flows` was sometimes returning TX and RX counters as 0 for the 51st and subsequent flows when more than 50 flows were configured. 
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed for flows containing multiple ethernet headers, where FCS was incorrectly added for inner ethernet header also, further resulting in incorrect data-integrity errors if data-integrity was enabled.


### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 

## Release  v1.61.0-9
> 1st September, 2026

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.61.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.61.0/artifacts/openapi.yaml)         |
| snappi                        | [1.61.0](https://pypi.org/project/snappi/1.61.0)        |
| gosnappi                      | [1.61.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.61.0)        |
| keng-controller               | [1.61.0-9](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.544](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.536](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.61.0-4](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.4.0](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.61.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.61.0-9](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |
| <b>ARM64</b>                                  |
| keng-controller-arm64         | [1.61.0-9](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller-arm64)    |
| ixia-c-traffic-engine-arm64   | [1.8.0.563](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine-arm64)       |


### Release Feature(s):
* <b><i>Ixia-C</i></b>: Support added for `packet_loss_duration` in flow metrics.
    - User needs to enable `packet_loss_duration` flow option during configuration to allow publishing of this metric.
        ```go
            config.Options().FlowOptions().SetPacketLossDuration(true)
        ```
    - To retrieve the metric use the following snippet.
        ```go
            for _, m := range flowMetrics.Items() {
                if m.HasPacketLossDuration() {
                    lossDuration := m.PacketLossDuration().Value()
                }
            }
        ```
    Note: gNMI Support will be available in a future release.

* <b><i>Ixia-C</i></b>: Support added for enabling and fetching `data-integrity` port statistics in `set_config` and `get_metrics`. [details](https://github.com/open-traffic-generator/models/pull/454)
    - To configure enable `data-integrity` at global level.
    ```go
        cfg.Options().PortOptions().SetDataIntegrity(true)
    ```
    - to fetch `data-integrity` metrics use the following snippet. 
        ```go
            req := gosnappi.NewMetricsRequest()
            reqPort := req.Port()
            reqPort.SetPortNames([]string{"port1", "port2"})
            res, err := client.GetMetrics(req)
        ```
        - If `data-integrity` is enabled, new object called `data-integrity` will be returned in the `port` metrics which will contain two new fields `total-frames-rx` and `error-frames-rx`.

    - gNMI support [details](https://github.com/open-traffic-generator/models-yang/pull/51):
        ```
            ports/port[name=*]/state/data-integrity
        ```
      Note: `featureprofiles` users needs to sync to latest otherwise retrieval of OTG Port counters/state using gNMI might give incorrect results.
    
    Note: Only frames generated from flows will have `data-integrity` enabled.

* <b><i>Ixia-C & UHD400</i></b>: Support added for enabling/disabling Overload Bit for ISIS simulated routers on the fly. [details](https://github.com/open-traffic-generator/models/pull/479)
    ```go
         setAction := gosnappi.NewControlAction()
            setOlBit := setAction.Protocol().Isis().UpdateOverloadBit()
            setOlBit.SetRouterNames([]string{"isis-sim1", "isis-sim2"})
            setOlBit.Set()/Unset()
        client.Api().SetControlAction(setAction)
    ```

* <b><i>Ixia-C & UHD400</i></b>: Support added for changing the metric of ISIS Simulated Links on the fly. [details](https://github.com/open-traffic-generator/models/pull/476)
    ```go
        cu := gosnappi.NewConfigUpdate()
        cu.Protocols().Isis().Interfaces().Add().
            SetNames([]string{"sim-link1", "sim-link2"}).
            Attributes().Add().SetMetric(100)
        // Additional groups of simulated links can be added 
        // for which metric has to be changed to a different value.
        msg1, err := client.UpdateConfig(cu)
    ```


### Bug Fix(s):
* <b><i>Ixia-C</i></b>: Issue is fixed where `get_metrics` was returning error `"panic: runtime error: index out of range [1] with length 0"` intermittently in some scenarios when it was invoked immediately after `set_control_state.traffic.flow_transmit.stop`.


### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 



## Release  v1.61.0-1
> 18th August, 2026

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.61.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.61.0/artifacts/openapi.yaml)         |
| snappi                        | [1.61.0](https://pypi.org/project/snappi/1.61.0)        |
| gosnappi                      | [1.61.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.61.0)        |
| keng-controller               | [1.61.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.544](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.534](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.61.0-2](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.4.0](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.61.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.61.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |
| <b>ARM64</b>                                  |
| keng-controller-arm64         | [1.61.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller-arm64)    |
| ixia-c-traffic-engine-arm64   | [1.8.0.563](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine-arm64)       |


### Release Feature(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for `packet_loss_duration` in flow metrics.
    - User needs to enable `packet_loss_duration` flow option during configuration to allow publishing of this metric.
        ```go
            config.Options().FlowOptions().SetPacketLossDuration(true)
        ```
    - To retrieve the metric use the following snippet.
        ```go
            for _, m := range flowMetrics.Items() {
                if m.HasPacketLossDuration() {
                    lossDuration := m.PacketLossDuration().Value()
                }
            }
        ```
    Note: gNMI Support will be available in a future release.

* <b><i>otg-gnmi-server</i></b> : Support has been added for batch calls. Users can now provide multiple paths in a single Get request and other supported gNMI calls.
    - Example: To fetch metrics of two flows and two ports in a single gNMI Get call, combine the following paths in a single query.
    ```
        /ports/port[name=p1]
        /ports/port[name=p2]
        /flows/flow[name=f1]
        /flows/flow[name=f2]
    ```

### Bug Fix(s):
* <b><i>Ixia-C</i></b>: Issue is fixed where `increment`/`decrement` was not working for the field `flows[i].packet[j].ipv6.hop_limit`.

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 


## Release  v1.58.0-16
> 31st July, 2026

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.58.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.58.0/artifacts/openapi.yaml)         |
| snappi                        | [1.58.0](https://pypi.org/project/snappi/1.58.0)        |
| gosnappi                      | [1.58.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.58.0)        |
| keng-controller               | [1.58.0-16](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.544](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.533](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.58.0-6](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.4.0](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.58.1](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.58.0-16](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |
| <b>ARM64</b>                                  |
| keng-controller-arm64         | [1.58.0-16](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller-arm64)    |
| ixia-c-traffic-engine-arm64   | [1.8.0.563](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine-arm64)       |


### Bug Fix(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where, in certain scenarios `keng-layer23-hw-server` container was observed to be taking up close to 100% cpu even when no tests were actively being run on it.

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where, `get_metrics` for flows was intermittently taking more than 2 minutes to complete and was returning zero values for `frames_tx`, `frames_rx`, `bytes_tx`, and `bytes_rx`.


### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 


## Release  v1.58.0-12
> 17th July, 2026

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.58.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.58.0/artifacts/openapi.yaml)         |
| snappi                        | [1.58.0](https://pypi.org/project/snappi/1.58.0)        |
| gosnappi                      | [1.58.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.58.0)        |
| keng-controller               | [1.58.0-12](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.544](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.533](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.58.0-4](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.4.0](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.58.1](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.58.0-12](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |
| <b>ARM64</b>                                  |
| keng-controller-arm64         | [1.58.0-12](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller-arm64)    |
| ixia-c-traffic-engine-arm64   | [1.8.0.563](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine-arm64)       |


### Release Feature(s):
* <b><i>Ixia-C</i></b>: Support added for extended IPv6 routing header type 4(IPv6 SR) in flows.
    ```go
        // go-snappi snippet​
        f1Eth := f1.Packet().Add().Ethernet()​
        ...
        f1Ip := f1.Packet().Add().Ipv6()​
        ...​

        // IPv6 SR Header ​
        f1ExtHdr := f1.Packet().Add().Ipv6ExtensionHeader()​
        f1SR := f1ExtHdr.Routing().SegmentRouting()​​
        f1SegList := f1SR.SegmentList()​
        f1SegList.Add().Segment().SetValue("5000:0:0:1:0:0:0:1")​
        f1SegList.Add().Segment().SetValue("1000:0:0:1:0:0:0:1")​
        ...
    ```

### Bug Fix(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where, BGP protocol `set_control_state` would return error `"Error occurred while starting protocol ... Unable find type: Ixia.Aptixia.Cpf.pcpu.BgpIpv4PeerPCPU"` intermittently, in setups where a chassis is being used concurrently by IxNetwork and Keng users. This would happen in certain scenarios when the protocol start from both the clients would occur very close to each other.

* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne) & UHD400</i></b>: Issue is fixed where, during a ISIS graceful restart, ISIS does not maintain existing adjacency with the DUT that is already up when the graceful restart is triggered.
 
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where, for a lag with multiple member ports, flows were not switching to available active member ports when the member port being used for transmission of packets for the flow was going down.

* <b><i>otg-gnmi-server</i></b>: Issue is fixed, gNMI is silently failing for batch queries where only the first provided path was being processed. This will now throw a clear error `"Batch query is not supported. The SubscriptionList must contain exactly one path (wildcards are allowed), but received <n>"`.

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 

## Release  v1.58.0-1
> 30th June, 2026

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.58.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.58.0/artifacts/openapi.yaml)         |
| snappi                        | [1.58.0](https://pypi.org/project/snappi/1.58.0)        |
| gosnappi                      | [1.58.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.58.0)        |
| keng-controller               | [1.58.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.544](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.532](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.58.0-2](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.4.0](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.58.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.58.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |
| <b>ARM64</b>                                  |
| keng-controller-arm64         | [1.58.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller-arm64)    |
| ixia-c-traffic-engine-arm64   | [1.8.0.563](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine-arm64)       |


### Release Feature(s):
* <b><i>Ixia Chassis & Appliances(AresOne-P)</i></b>: Support added for Macsec & MKA over devices. [details](https://github.com/open-traffic-generator/models/pull/459)
  ```go
      // -- Macsec Config
      device := config.Devices().Add().SetName("device1")
      eth1 := device.Ethernets().Add().SetName("eth1").SetMac("00:00:11:01:01:01")
      eth1.Connection().SetPortName("p1")
      ...
      macsec := device.Macsec().EthernetInterfaces().Add().SetEthName(eth1.Name()).SecureEntity().SetName("eth1-macsec")
      macsec.DataPlane().Encapsulation().CryptoEngine().EncryptDecrypt().HardwareAcceleration().InlineCrypto()
      mka := macsec.KeyGenerationProtocol().Mka().SetName("eth1-mka")
      mka.Basic().KeySource().Psk()
      mka.Basic().KeySource().Psks().Add().
        SetCakValue("0123456789ABCDEF0123456789ABCDEF").SetCakName("AABBCCDD")
      mka.Tx().SecureChannels().Add().SetName("eth1-sc").SetSystemId(eth1.Mac())
  ```

  <b><i>Notes</i></b>:
    - This feature is supported only on AresOne-P load module in all fan-out Macsec modes.
    - IxOS version 26.1.2605.1 0.HF002490 must be installed on the chassis which is a hot fix build over IxOS 26.1.EA release.
    - To see decrypted packets, Keysight specific wireshark should be used, which can be download from: [version: 3.2.6.345](https://downloads.ixiacom.com/support/downloads_and_updates/public/IxNetwork/26.0.0/26.0.2601.6/wireshark.exe)
    - If an issue is encountered during Macsec testing on this hardware which is not resolved after rebooting the ports, it might be required to switch the ports to non-macsec mode and back to macsec mode for the ports to become usable again.
      - This can be done through WebUI or using RestAPI calls to the chassis.

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for enabling/disabling Overload Bit for ISIS simulated routers on the fly. [details](https://github.com/open-traffic-generator/models/pull/479)
    ```go
         setAction := gosnappi.NewControlAction()
            setOlBit := setAction.Protocol().Isis().UpdateOverloadBit()
            setOlBit.SetRouterNames([]string{"isis-sim1", "isis-sim2"})
            setOlBit.Set()/Unset()
        client.Api().SetControlAction(setAction)
    ```

### Bug Fix(s):
* <b><i>Ixia-C</i></b>: Issue is fixed where, if multiple flows are configured with flow tracking disabled , only the first such flow was being erroneously transmitted even if start is triggered for all or other configured flows.
* <b><i>Ixia-C</i></b>: Issue is fixed to handle auto `protocol` type for IPv4/v6 header preceding MPLS, or return a more specific warning for unsupported header sequence in flows with `protocol` type set as `auto`.

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 


## Release  v1.57.0-2
> 16th June, 2026

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.57.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.57.0/artifacts/openapi.yaml)         |
| snappi                        | [1.57.0](https://pypi.org/project/snappi/1.57.0)        |
| gosnappi                      | [1.57.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.57.0)        |
| keng-controller               | [1.57.0-2](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.544](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.531](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.57.0-2](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.4.0](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.57.2](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.57.0-2](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |
| <b>ARM64</b>                                  |
| keng-controller-arm64         | [1.55.0-2](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller-arm64)    |
| ixia-c-traffic-engine-arm64   | [1.8.0.563](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine-arm64)       |


### Release Feature(s):
* <b><i>Ixia Chassis & Appliances(AresOne-P)</i></b>: Support added for Macsec & MKA over LAG ports. [details](https://github.com/open-traffic-generator/models/pull/459)
  ```go
      // -- Macsec Config
      macsec1 := lagPort1.Macsec()
      secy1 := macsec1.SecureEntity().SetName(macsecPeerName)
      secy1Encapsulation := secy1.DataPlane().Encapsulation()
      secy1Encapsulation.CryptoEngine().EncryptDecrypt().HardwareAcceleration().InlineCrypto()
  
      // -- MKA Config
      mka := secy1.KeyGenerationProtocol().Mka().SetName("PeerA-Mka")
      mka.Basic().KeySource().Psk()
  
      mka.Basic().SetKeyDerivationFunction(gosnappi.MkaBasicKeyDerivationFunctionEnum("aes_cmac_128"))
      mka.Basic().SetSendIcvIndicatiorInMkpdu(false)
      mka.Basic().SetMkaVersion(2)
      scs := mka.Basic().SupportedCipherSuites()
      scs.SetGcmAes256(false)
      scs.SetGcmAesXpn256(false)
  
      onePsk := mka.Basic().KeySource().Psks().Add()
      onePsk.SetCakValue(cak)
      onePsk.SetCakName(ckn)
      secureChannel := mka.Tx().SecureChannels().Add()
      secureChannel.SetName("SecureChannel1").
          SetSystemId(lagPort1.Ethernet().Mac())
  ```
  - To fetch OTG metrics use the following:
    ```go
      // -- MKA Metrics
      reqMetrics := gosnappi.NewMetricsRequest()
      reqMka := reqMetrics.Mka()
      res, err := client.GetMetrics(reqMetrics)
     

      // -- Macsec Metrics
      reqMetrics := gosnappi.NewMetricsRequest()
      reqMacsec := reqMetrics.Macsec()
      res, err := client.GetMetrics(reqMetrics) 
      // Supported Macsec Metrics are session_state, session_flap_count, 
      // in_pkts_ok, in_pkts_bad, in_pkts_not_valid, in_pkts_invalid, 
      // in_octets_validated, in_octets_decrypted
    ```
  - To fetch gNMI metrics use the following:
    ```sh
      # -- MKA Metrics
      /mka/peers/peer[name=*]

      # -- Macsec Metrics
      /macsec/interfaces/interface[name=*]
      # Supported Macsec Metrics from gNMI are session-state, flaps, 
      # rx-valid-pkts. rx-bad-pkts, rx-invalid-pkts
    ```

  <b><i>Notes</i></b>:
    - This feature is supported only on AresOne-P load module in RG mode = “4 x 100GE_MACSEC”.
      - This mode should be set in chassis manually before running Macsec test.
    - IxOS version 26.1.2605.1 0.HF002490 must be installed on the chassis which is a hot fix build over IxOS 26.1.EA release.
    - To see decrypted packets, Keysight specific wireshark should be used, which can be download from: [version: 3.2.6.345](https://downloads.ixiacom.com/support/downloads_and_updates/public/IxNetwork/26.0.0/26.0.2601.6/wireshark.exe)
    - If an issue is encountered during Macsec testing on this hardware which is not resolved after rebooting the ports, it might be required to switch the ports to non-macsec mode and back to macsec mode for the ports to become usable again.
      - This can be done through WebUI or using RestAPI calls to the chassis.

* <b><i>Ixia-C</i></b>: Support added for `LACP` header in flow. [details](https://github.com/open-traffic-generator/models/pull/435)
    ```go
        f1Eth := flow.Packet().Add().Ethernet()
        f1Eth.Src().SetValue("00:00:00:00:00:AA")
        f1Eth.Dst().SetValue("01:80:C2:00:00:02")

        f1Lacp := flow.Packet().Add().Lacp()
        f1Lacpdu := f1Lacp.Lacpdu()

        f1LacpActor := f1Lacpdu.Actor()
        f1LacpActor.SystemPriority().SetValue(32768)
        f1LacpActor.SystemId().SetValue("00:00:00:00:00:AA")
        f1LacpActor.Key().SetValue(13)
        f1LacpActor.PortPriority().SetValue(32768)
        f1LacpActor.PortNumber().SetValue(25)
        f1LacpActor.ActorState().Activity.SetValue(1)
        f1LacpActor.ActorState().Aggregation.SetValue(1)
        f1LacpActor.ActorState().Collecting.SetValue(1)

        f1LacpPartner := f1Lacpdu.Partner()
        f1LacpPartner.SystemPriority().SetValue(32768)
        f1LacpPartner.SystemId().SetValue("00:0c:29:1e:a2:6d")
        f1LacpPartner.Key().SetValue(1)
        f1LacpPartner.PortPriority().SetValue(32768)
        f1LacpPartner.PortNumber().SetValue(1)
        f1LacpPartner.PartnerState().Distributing.SetValue(1)  
    ```

    Note: `flows[i].metrics.enable` should be set to `false`, to ensure that instrumentation data is not appended to the `LACP` PDU being transmitted on the wire.

* <b><i>ARM64 Support</i></b>: Support is now available for native arm64 images for keng-controller, ixia-c-traffic-engine & keng-licenseserver.
    - Notes:
        - This is meant for standalone deployment of aforementioned containers in docker environment, not in KNE environments.
        - Method of deployment will remain the same, just image path should point to the location of arm64 image variants (metioned in build details under <b>ARM64</b> section).
         
### Bug Fix(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where OSPFv3 does not come up and stays in ExStart state due to MTU having lesser value than expected in DBDescription packet transmitted.

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 


## Release  v1.55.0-1
> 2nd June, 2026

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.55.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.55.0/artifacts/openapi.yaml)         |
| snappi                        | [1.55.0](https://pypi.org/project/snappi/1.55.0)        |
| gosnappi                      | [1.55.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.55.0)        |
| keng-controller               | [1.55.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.544](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.530](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.55.0-3](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.4.0](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.55.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.55.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |


### Release Feature(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for CFM packet header for `op_code` of type `ccm`, `lbm` and `lbr` in flows. [details](https://github.com/open-traffic-generator/models/pull/468)
  - User can configure CCM message using following snippet,
    ```go
        flow1.Packet().Add().Ethenet()
        cfmPdu := flow1.Packet().Add().Cfm()
        ...
        cfmPdu.SetMdLevel(0)
        ccm := cfmPdu.OpCode().Ccm()
        ...
        ccm.MaEndpointIdentifier().SetValue(1000)
        cfm := ccm.EthernetOamProtocol().Cfm()
        cfm.MdName().SetCharStr("testdomain")
        cfm.ShortMaName().SetCharStr("test")
    ```
  - User can configure LBM message using following snippet,
    ```go
      flow2.Packet().Add().Ethenet()
      cfmPdu := flow2.Packet().Add().Cfm()
      cfmPdu.SetMdLevel(0)
      lbm := cfm.OpCode().Lbm()
      lbm.TransactionId().SetValue(100)
    ```
         
### Bug Fix(s):
* <b><i>Ixia-C</i></b>: Issue is fixed where `flow[i].packet[j].ipv4.options[k].choice=router_alert` was resulting in error `"Flow <name> has IPv4 options specified, which is currently supported for OTG-HW only"` on `set_config`. This was affecting tests which required RSVP raw traffic flows.

* <b><i>Ixia-C & UHD400</i></b>: Issue is fixed where if previously tests had been run which had loopback interfaces configured, running BMP tests in active mode would intermittently result in a `ixia-c-protocol-engine` crash.

* <b><i>Ixia-C & UHD400</i></b>: Issue is fixed where if previously tests had been run which had loopback interfaces configured, running BMP tests in passive mode would result in BMP session not coming up.

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where sometimes errors from `keng-layer23-hw-server` was not being propagated to the test program where the error message exceeded 8000 bytes.

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 


## Release  v1.54.0-1
> 18th May, 2026

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.54.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.54.0/artifacts/openapi.yaml)         |
| snappi                        | [1.54.0](https://pypi.org/project/snappi/1.54.0)        |
| gosnappi                      | [1.54.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.54.0)        |
| keng-controller               | [1.54.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.528](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.54.0-3](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.4.0](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.54.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.54.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |


### Release Feature(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for changing the metric of ISIS Simulated Links on the fly. [details](https://github.com/open-traffic-generator/models/pull/476)
    ```go
        cu := gosnappi.NewConfigUpdate()
        cu.Protocols().Isis().Interfaces().Add().
            SetNames([]string{"sim-link1", "sim-link2"}).
            Attributes().Add().SetMetric(100)
        // Additional groups of simulated links can be added 
        // for which metric has to be changed to a different value.
        msg1, err := client.UpdateConfig(cu)
    ```
    
### Bug Fix(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where providing port locations in new format ("<chassis>/<card>.<port>") for `AresOne` configured in breakout mode was returning an error on `set_config`.

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 


## Release  v1.53.0-13
> 6th May, 2026

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.53.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.53.0/artifacts/openapi.yaml)         |
| snappi                        | [1.53.0](https://pypi.org/project/snappi/1.53.0)        |
| gosnappi                      | [1.53.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.53.0)        |
| keng-controller               | [1.53.0-13](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.523](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.53.0-10](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.4.0](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.53.2](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.53.0-13](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |

### Notes:
* <b><i>featureprofiles</b></i>: Users needs to sync to latest `featureprofiles` when upgrading to `Release v1.53.0-13`, otherwise retrieval of OTG Port counters/state and BGP/BGP+ Peer state using gNMI might give incorrect results.
* <b><i>Deprecated IxOS Versions</b></i>: For Ixia Chassis & Appliances(Novus, AresOne) users,
    - IxOS versions earlier than `10.80.EA` are considered deprecated and will trigger a warning.
    - Upgrade to `10.80.EA` or later is strongly recommended.
    - Support for versions below `10.80.EA` will be discontinued in a future release (not before June 30, 2026)."


### Release Feature(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: gNMI support added for port `speed` in port metrics. This will contain the negotiated HW port speed in `KBps`.
    ```gNMI
        ports/port[name=*]/state/speed
    ```
    - Examples are given below.
        - 100 Gbps is 100 * 1000 * 1000 / 8 = 12500000 KBps,
        - 1.6 Tbps (high performance devices) is 1.6 * 1000 * 1000 * 1000 / 8 = 200000000 KBps,
        - 10 Mbps (legacy devices) is 10 * 1000 / 8 = 1250 KBps

* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne) & UHD400</i></b>: gNMI supported added for BGP/BGP+ MPLS unicast learned information.
    ```gNMI
        bgp-peers/bgp-peer[name=*]/ipv4-mpls-unicast-prefixes/ipv4-mpls-unicast-prefix[address=*][prefix-length=*][origin=*][path-id=*]/state/labels

        bgp-peers/bgp-peer[name=*]/ipv6-mpls-unicast-prefixes/ipv6-mpls-unicast-prefix[address=*][prefix-length=*][origin=*][path-id=*]/state/labels
    ```
    Note: Other attributes are exposed in the similar manner as for `unicast-ipv4/v6-prefixes`.
    
### Bug Fix(s):
* <b><i>Ixia-C</i></b>: Issue is fixed where increment/decrement was not working for the field `flows[i].packet[j].ipv4.time_to_live`.
* <b><i>Ixia-C</i></b>: Issue is fixed where increment/decrement was not working for the field `flows[i].packet[j].ipv4.priority.raw`.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where enabling OSPFv2 Traffic Engineering was resulting in `SetConfig` failure with `"Object reference not set to an instance of an object."` error.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where `GetStates` for `ipv4/v6_neighbors` was failing with `"Object reference not set to an instance of an object"` error if simulated interfaces were included in the configuration.

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 


## Release  v1.53.0-1 (Latest)
> 21st April, 2026

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.53.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.53.0/artifacts/openapi.yaml)         |
| snappi                        | [1.53.0](https://pypi.org/project/snappi/1.53.0)        |
| gosnappi                      | [1.53.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.53.0)        |
| keng-controller               | [1.53.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.522](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.53.0-3](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.4.0](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.53.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.53.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |


### Release Feature(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for disabling/enabling ISIS Simulated Links on the fly. [details](https://github.com/open-traffic-generator/models/pull/465)
    ```go
        cs := gosnappi.NewControlState()
        cs.Protocol().Isis().SimulatedLinks().
            SetNames([]string{"isisSimLink1", "isisSimLink2"}).
            SetState(gosnappi.StateProtocolIsisSimLinksState.DOWN/UP)
    ```
    Note: Links will be disconnected from both directions for supplied simulated links.

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added port speed in port metrics. [details](https://github.com/open-traffic-generator/models/pull/472)
    - New attribute named `speed` is now available in port metrics response. This will contain the negotiated HW port speed in `KBps`. 
    - Examples are given below.
        - 100 Gbps is 100 * 1000 * 1000 / 8 = 12500000 KBps,
        - 1.6 Tbps (high performance devices) is 1.6 * 1000 * 1000 * 1000 / 8 = 200000000 KBps,
        - 10 Mbps (legacy devices) is 10 * 1000 / 8 = 1250 KBps

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for GTPv1 & GTPv2 packet headers in flows.
    - To configure GTPv2 packet:
        ```go
            flow := config.Flows().Add()
            ...
            eth := flow.Packet().Add().Ethernet()
            ...
            ip := flow.Packet().Add().Ipv4()
            ...

            udp := flow.Packet().Add().Udp()
            udp.SrcPort().SetValue(uint32(5000))
            udp.DstPort().SetValue(uint32(2123)) // 2123 is GTPv2

            gtp := flow.Packet().Add().Gtpv2()
            gtp.PiggybackingFlag().SetValue(1)
            gtp.TeidFlag().SetValue(1)
            gtp.MessageType().SetValue(32)
            gtp.Teid().SetValue(1)
            gtp.SequenceNumber().SetValue(10)
            gtp.Spare1().SetValue(1)
            gtp.Spare2().SetValue(1)
        ```
    - To configure GTPv1 flow:
        ```go
            flow := config.Flows().Add()
            ...
            eth := flow.Packet().Add().Ethernet()
            ...
            ip := flow.Packet().Add().Ipv4()
            ...

            udp := flow.Packet().Add().Udp()
            udp.SrcPort().SetValue(uint32(4000))
            udp.DstPort().SetValue(uint32(2152)) // 2152 is GTPv1

            gtp := flow.Packet().Add().Gtpv1()
            gtp.MessageType().SetValue(255)
            gtp.Teid().SetValue(10)

            inner := flow.Packet().Add().Ipv4()
            inner.Src().SetValue("11.0.0.1")
            inner.Dst().SetValue("12.0.0.1")
        ```
    Note: GTPv1 & GTPv2 flows are already supported in `Ixia-C`.

* <b><i>Keng-Operator</i></b>: Deprecated `gcr.io/kubebuilder/kube-rbac-proxy` is now removed.
    Note: Users of the `keng-operator` should now use the `yaml` published corresponding to the release at [ixiatg-operator.yaml(v0.4.0)](https://github.com/open-traffic-generator/keng-operator/releases/download/v0.4.0/ixiatg-operator.yaml)

    Example: The `yaml` at [openconfig/kne/manifests/keysight/ixiatg-operator.yaml](https://github.com/openconfig/kne/blob/main/manifests/keysight/ixiatg-operator.yaml) for usage in KNE environment.
    
### Bug Fix(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Attempted fix is included for intermittent issue where a test initially fails with `"context deadline exceeded"` for `set_config` and subsequent API calls, returned the error `"Processing of previous API in keng-layer23-hw-server still in progress. Cannot execute current API"`. 
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where incorrect information was being returned for contents of `is_reachability_tlvs` and `extended_is_reachability_tlvs`.
    - In `get_states` response for `isis_lsps.lsps[i].tlvs[j].is_reachability_tlvs[k]/extended_is_reachability_tlvs[k]`.
    - In gNMI response for `isis-routers/isis-router[name=*]/state/link-state-database/lsp-states/lsps[lsp-id=*][pdu-type=*]/tlvs/is-reachability|extended-is-reachability`.
* <b><i>Ixia-C & UHD400</i></b>: Issue is fixed where intermittent crash was seen for long duration run with multiple tests when starting `BGP/BGP+` with back trace containing `"ix_set_ifindex, nsm_util_interface_address_add, bgp_nsm_recv_address"` keywords.

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 

## Release  v1.51.0-1
> 1st April, 2026

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.51.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.51.0/artifacts/openapi.yaml)         |
| snappi                        | [1.51.0](https://pypi.org/project/snappi/1.51.0)        |
| gosnappi                      | [1.51.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.51.0)        |
| keng-controller               | [1.51.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.517](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.51.0-2](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.51.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.51.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |


### Release Feature(s):
* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne) & UHD400</i></b>: Support added for allowing user to specify a delay between Notification and FIN for BGP/BGP+ `set_control_action`. [details](https://github.com/open-traffic-generator/models/pull/460)
    - User can enable BGP/BGP+ FIN delay using following snippet, 
        ```go
            ceaseAction := gosnappi.NewControlAction()
            ceaseAction.Protocol().Bgp().Notification().
                        SetNames([]string{"BGP4.peer"}).
                        Custom().SetCode(6).SetSubcode(6).
                        SetFinDelay(500) // wait for 500 millisecond before tearing down connection.

         ```
    Note: Normally DUT will initiate the TCP FIN on receiving the Notification before the time expires.

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for `flows[i].packet.ipv4.options.timestamp` and `flows[i].packet.ipv4.options.end_of_options`. [details](https://github.com/open-traffic-generator/models/pull/464)
    - IPv4 `timestamp` option can be configured using following snippet,
    ```go
        ipv4 := gosnappi.NewConfig().Flows().Add().Packet().Add().Ipv4()
        ts := ipv4.Options().Add().Timestamp()
        tsFormat := ts.Format().Timestamps().Add() // Other options for ts format are Format().AddressAndTimestamps() and Format().PrespecifiedAddressAndTimestamps()
    ```
    
    - IPv4 `end_of_options` option can be added using following snippet,
    ```go
        ipv4.Options().Add().EndOfOptions()
    ```

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 


## Release  v1.48.0-5
> 11th March, 2026

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.48.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.48.0/artifacts/openapi.yaml)         |
| snappi                        | [1.48.0](https://pypi.org/project/snappi/1.48.0)        |
| gosnappi                      | [1.48.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.48.0)        |
| keng-controller               | [1.48.0-5](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.507](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.48.0-4](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.48.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.48.0-5](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |


### Release Feature(s):
* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne) & UHD400</i></b>: Support added for retrieval of BGP MPLS IPv4/v6 labeled unicast prefixes. [details](https://github.com/open-traffic-generator/models/pull/447)
    - To enable storage of MPLS prefixes, 
        ```go
            bgpPeer.LearnedInformationFilter().SetIpv4MplsUnicastPrefix(true).SetIpv6MplsUnicastPrefix(true)
         ```
    - To fetch prefixes,
        ```go
            req := gosnappi.NewStatesRequest()
            req.BgpPrefixes().SetBgpPeerNames(peerNames)
            req.BgpPrefixes().SetPrefixFilters([]gosnappi.BgpPrefixStateRequestPrefixFiltersEnum{
                gosnappi.BgpPrefixStateRequestPrefixFilters.IPV4_MPLS_UNICAST,
                gosnappi.BgpPrefixStateRequestPrefixFilters.IPV6_MPLS_UNICAST,
            })
            res, _ := client.GetStates(req)
            // MPLS Prefix information can be accessed within the following objects.
            res.BgpPrefixes().Ipv4MplsUnicastPrefixes()
            res.BgpPrefixes().Ipv6MplsUnicastPrefixes()
        ```
    Note: `gNMI` support will be added in subsequent sprints.

* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne) & UHD400</i></b>: Support added for sending and withdrawing IPv4 routes from BGPv4 peers using `MP_REACH/UNREACH` NLRIs. [details](https://github.com/open-traffic-generator/models/pull/439)
    ```go
        bgpPeer := bgpIntf.
                Peers().
                Add().
                ...
                .SetTraditionalNlriForIpv4Routes(false) 
    ```
    Note: Default behavior is to send/withdraw IPv4 routes from BGPv4 peers using `Traditional REACH/UNREACH` NLRI.

### Bug Fix(s):
<b><i>Ixia-C & UHD400</i></b> Issue is fixed in DHCPv4 client where the client was unable to use the offered address provided by pre-configured DHCPv4 server.

<b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b> Issue is fixed for RSVP-TE where assigned ERO was not being published for `get_states` for `rsvp_lsps[i].ipv4_lsps[j].eros` on the ingress test port.

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 


## Release  v1.45.0-5
> 20th February, 2026

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.45.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.45.0/artifacts/openapi.yaml)         |
| snappi                        | [1.45.0](https://pypi.org/project/snappi/1.45.0)        |
| gosnappi                      | [1.45.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.45.0)        |
| keng-controller               | [1.45.0-5](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.504](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.45.0-4](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.45.1](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.45.0-5](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |


### Release Feature(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for enabling and fetching `data-integrity` port statistics in `set_config` and `get_metrics`. [details](https://github.com/open-traffic-generator/models/pull/454)
    - To configure enable `data-integrity` at global level.
    ```go
        cfg.Options().PortOptions().SetDataIntegrity(true)
    ```
    - to fetch `data-integrity` metrics use the following snippet. 
        ```go
            req := gosnappi.NewMetricsRequest()
            reqPort := req.Port()
            reqPort.SetPortNames([]string{"port1", "port2"})
            res, err := client.GetMetrics(req)
        ```
        - If `data-integrity` is enabled, new object called `data-integrity` will be returned in the `port` metrics which will contain two new fields `total-frames-rx` and `error-frames-rx`.

    - gNMI support [details](https://github.com/open-traffic-generator/models-yang/pull/51):
        ```
            ports/port[name=*]/state/data-integrity
        ```
      Note: `featureprofiles` users needs to sync to latest otherwise retrieval of OTG Port counters/state using gNMI might give incorrect results.
    
    Note: Only frames generated from flows will have `data-integrity` enabled.

* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne) & UHD400</i></b>: Support added for capturing `rx` packets on ports using `pcapng` format.
    ```go
        c1 := config.Captures().Add().SetName("Capture")
        c1.SetPortNames([]string{"port1"})
        c1.SetFormat("pcapng")

    ```

* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne) & UHD400</i></b>: gNMI support is added for `link-bandwidth` subtype in `transitive_2octet_as_type` under `extended_communities` for BGP/BGP+ routes in `get_states`. [details](https://github.com/open-traffic-generator/models-yang/pull/50)
    ```
      bgp-peers/bgp-peer[name=*]/unicast-ipv4-prefixes/unicast-ipv4-prefix/state/extended-community[i]/structured/transitive_2octet_as_type/link_bandwidth_subtype

      bgp-peers/bgp-peer[name=*]/unicast-ipv6-prefixes/unicast-ipv6-prefix/state/extended-community[i]/structured/transitive_2octet_as_type/link_bandwidth_subtype
    ```
    Note: `featureprofiles` users needs to sync to latest otherwise retrieval of OTG BGP state using gNMI might give incorrect results.

### Bug Fix(s):
* <b><i>Ixia-C & UHD400</i></b>: Issue is fixed in BGP/BGP+ where the pod/container would sometimes restart on trying to start BGP for the first time with `ixstack_bgp_accept_check` backtrace present in the protocol-engine logs, especially on slower systems.

* <b><i>Ixia-C & UHD400</i></b>: The default mode of transmission of BGPv4 routes from BGP peers is changed from `MP_REACH/UNREACH` to `Traditional REACH/UNREACH`, to bring it in sync with default behavior of Ixia Chassis & Appliances(Novus, AresOne).

* <b><i>otg-gnmi-server</i></b>: Issue is fixed in `models-yang` due to which error `schema "lsp-id": "192000002001-00-00" does not match regular expression pattern "^([0-9a-fA-F]*)$"` would be seen during gNMI client validation when accessing ISIS `lsp-id` using `/isis-routers/isis-router[name=*]/state/link-state-database/lsp-states/lsps[lsp-id=*][pdu-type=*]/state/lsp-id`.

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 


## Release  v1.44.0-8
> 9th February, 2026

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.44.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.44.0/artifacts/openapi.yaml)         |
| snappi                        | [1.44.0](https://pypi.org/project/snappi/1.44.0)        |
| gosnappi                      | [1.44.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.44.0)        |
| keng-controller               | [1.44.0-8](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.501](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.44.0-8](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.44.1](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.44.0-8](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |


### Release Feature(s):
* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne) & UHD400</i></b>: Support added for `link_bandwidth_subtype` in `transitive_2octet_as_type` under `extended_communities` for BGP/BGP+ routes in `set_config` and `get_states`. [details](https://github.com/open-traffic-generator/models/pull/455)
    - To configure:
        ```go
            ext_comm := route.ExtendedCommunities().Add()
            ext_comm.Transitive2OctetAsType().LinkBandwidthSubtype().
                            SetGlobal2ByteAs(peer.AsNumber()).
                            SetBandwidth(10000.0)
        ```
    - To fetch:
        ```go
            req := gosnappi.NewStatesRequest()
            req.BgpPrefixes().SetBgpPeerNames(peerNames)
            res, err := client.GetStates(req)
            if err != nil {
                return nil, err
            }
            
            learnedRoutes := res.BgpPrefixes()
            liFirstPeer := actualBGPv4Prefix.Items()[0]
            route := liFirstPeer.Ipv4UnicastPrefixes().Items()[0]
            extComm := route.ExtendedCommunities().Items()[0]
            if ( extComm.Structured().Transitive2OctetAsType().LinkBandwidthSubtype().Bandwidth()!= 1000.0 ||
                    extComm.Structured().Transitive2OctetAsType().LinkBandwidthSubtype().Global2ByteAs() != 65000){
                    t.Fatal("Bandwidth value / AS value not as expected.")
            }
        ```
    Note: gNMI support will be added in the subsequent sprint once `ondatra` incorporates latest [`models-yang`](https://github.com/open-traffic-generator/models-yang/pull/50).

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for auto detection of port left in dirty state by other user and automatic reboot during `set_config`.
 

### Bug Fix(s):
* <b><i>otg-gnmi-server</i></b>: Issue is fixed in `models-yang` due to which error `validation failed: /device/flows/flow/tagged-metrics/tagged-metric/state/tags/tag-value/value-as-hex: schema "value-as-hex": "0x02" does not match regular expression pattern "^([0-9a-fA-F]*)$"` would be seen during gNMI client validation for tagged metrics.

* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne) & UHD400</i></b>: Issue is fixed where incorrect packet template related to ICMPv6 over IPv4 and ICMPv4 over IPv6 was incorrectly accepted by the controller, resulting in incorrect behavior including `context deadline exceeded` error. Instead proper error will now be returned on `set_config` and only valid configurations of `icmp` over `ipv4` and `icmpv6` over `ipv6` will be accepted.

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where in certain scenarios the time taken for `set_config` API was seen to be increasing for large number of iterations.

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 

## Release  v1.43.0-7
> 29th January, 2026

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.43.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.43.0/artifacts/openapi.yaml)         |
| snappi                        | [1.43.0](https://pypi.org/project/snappi/1.43.0)        |
| gosnappi                      | [1.43.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.43.0)        |
| keng-controller               | [1.43.0-7](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.494](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.43.0-3](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.43.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.43.0-7](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |


### Release Feature(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `reboot` support is added for port in `set_control_action`.
    ```go
        // port reboot action with empty port-names - to reboot all ports in the otg configuration
        ca1 := gosnappi.NewControlAction()
        ca1.Port().Reboot()
        result, err := client.Api().SetControlAction(ca1)

        // port reboot action with specific port-names - to reboot specific ports in the otg configuration
        ca2 := gosnappi.NewControlAction()
        ca2.Port().Reboot().SetPortNames([]string{"port1", "port2"})
        result, err := client.Api().SetControlAction(ca2)
    ```
    - same could be achieved using `curl`/`Rest Api` after a successful `set_config` operation,
        ```bash
            curl -k -X POST -H "Content-Type: application/json" --data-binary "@rebootports.json" https://<controller-ip>:8443/control/action

            // port reboot action with empty port-names - to reboot all ports in the otg configuration
            rebootports.json:
            {
                "choice": "port",
                "port": {
                    "choice": "reboot"
                }
            }

            // port reboot action with specific port-names - to reboot specific ports in the otg configuration
            rebootports.json:
            {
                "choice": "port",
                "port": {
                    "choice": "reboot",
                    "reboot":{
                        "port_names": ["port1", "port2"]
                    }
                }
            }
        ```

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 

## Release  v1.42.1-4
> 22nd December, 2025

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.42.1](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.42.1/artifacts/openapi.yaml)         |
| snappi                        | [1.42.1](https://pypi.org/project/snappi/1.42.1)        |
| gosnappi                      | [1.42.1](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.42.1)        |
| keng-controller               | [1.42.1-4](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.491](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.42.1-2](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.42.5](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.42.1-4](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |


### Release Feature(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `ping` support is added for IPv4/v6 protocol in `set_control_action`.
    ```go
        // IPv4 Ping
        ca := gosnappi.NewControlAction()
        pa := ca.Protocol().Ipv4().Ping()
        // If the requests list is not provided, by default ping will be invoked for all IPv4 and IPv4 Loopback interfaces in the current configuration.
        // requests is list of local IPv4 interface name + Destination IPv4 tuple
        for _, req := range requests {
            pingReq := gosnappi.NewActionProtocolIpv4PingRequest().SetSrcName(req.SrcName).SetDstIp(req.DstIp)
            pa.Requests().Append(pingReq)
        }

        result, err := client.Api().SetControlAction(ca)

        // process responses
        pingResponseItems := result.Response().Protocol().Ipv4().​Ping().Responses().Items()
        for _, actM := range pingResponseItems {
            t.Logf("%v  %v : %v", actM.SrcName(), actM.DstIp(), actM.Result()) // Where Result is success or failure.
        }

        // IPv6 Ping
        ca := gosnappi.NewControlAction()
        pa := ca.Protocol().Ipv6().Ping()
        // If the requests list is not provided, by default ping will be invoked for all IPv6 and IPv6 Loopback interfaces in the current configuration.
        // requests is list of local IPv6 interface name + Destination IPv6 tuple
        for _, req := range requests {
            pingReq := gosnappi.NewActionProtocolIpv6PingRequest().SetSrcName(req.SrcName).SetDstIp(req.DstIp)
            pa.Requests().Append(pingReq)
        }

        // Result processing is similar to IPv4 above.
    ```
    - using `curl`/`Rest Api`,
        ```bash
            curl -k -X POST -H "Content-Type: application/json" --data-binary "@ping.json" https://<controller-ip>:8443/control/action

            cat ping.json
            {
                "choice": "protocol",
                    "protocol": {
                        "choice": "ipv4",
                        "ipv4": {
                            "choice": "ping"
                    }
                }
            }
        ```
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support of Ingress Flow tracking is added for any combination of supported fields with `metric_tags` up to a maximum combined tracking bits of 12, which includes flow tracking as well.

    ```go
        flow := cfg.Flow().Add()​
        flow.Packet().Add().Ethernet()​
        ipv4 := flow.Packet().Add().Ipv4()​
        ipv4.Src().MetricTags().Add().SetName("src").SetLength(32)​ // Currently the maximum length of the field being tracked must be provided.
        ipv4.Dst().MetricTags().Add().SetName("dst").SetLength(32) // Ingress tracking for partial bits in a field is not supported.
    ```
    - User can set `get_metrics.flow.tagged_metrics.include=false` not to include `tagged_metrics` in the `flow_metrics` response.
    - Specific `tagged_metrics` can be fetched by setting `get_metrics.flow.tagged_metrics.filters[i].name`.
    - Support is available in gNMI to fetch the drill-down statistics for ingress tracking as follows. [details](https://github.com/open-traffic-generator/models-yang/blob/main/artifacts/open-traffic-generator-flow.txt):
        ```
            1. Flow level metrics + Tagged Metrics:
                example path: "flows/flow[name=f1]“
            2. Only Tagged metrics 
                example path: "flows/flow[name=f1]/tagged-metrics“
            3. Filtered Tagged metrics: 
                example path: "flows/flow[name=f1]/tagged-metrics/tagged-metric[name-value-pairs=flow_ipv6_dst=0x2]”
        ```

    Note: Ingress and Egress tracking together, is currently not supported.

### Bug Fix(s):
* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne) & UHD400</i></b>: Issue is fixed where context deadline was being seen intermittently for large ISIS configurations especially with Simulated Topology for repeated `set_config`, `set_control_state.protocol.start/stop` actions, due to port crashes while processing ISIS Hellos.


### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 


## Release  v1.42.0-4
> 8th December, 2025

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.42.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.42.0/artifacts/openapi.yaml)         |
| snappi                        | [1.42.0](https://pypi.org/project/snappi/1.42.0)        |
| gosnappi                      | [1.42.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.42.0)        |
| keng-controller               | [1.42.0-4](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.488](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.42.0-4](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.42.4](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.42.0-4](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |


### Release Feature(s):
* <b><i>Ixia-C, UHD400 & Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for BGP Monitoring Protocol (BMP). [details](https://github.com/open-traffic-generator/models/pull/427)
    ```go
        p1 := config.Ports().Add().SetName("p1").SetLocation("...")
        device := config.Devices().Add().SetName("p1.dev1")
        ...
        bmpIntf := device.Bmp().Ipv4Interfaces().Add()
        bmpIntf.SetIpv4Name("p1.dev1.eth1.ipv4")

        bmpServer := bmpIntf.Servers().Add()
        bmpServer.SetName(device.Name()+".bmp")
        bmpServer.SetClientIp("1.1.1.1")
        // To control which TCP port on which to accept requests from DUT BMP Client.
        bmpServer.Connection().Passive().SetListenPort(10123)

        //To store all routes
        //bmpServer.PrefixStorage().Ipv4Unicast().Store()

        //Store specifically needed routes
        discard := bmpServer.PrefixStorage().Ipv4Unicast().Discard()
        discard.Exceptions().Add().
                SetIpv4Prefix("172.16.0.0").
                SetPrefixLength(16)

        //Store all IPv6 prefixes
        // bmpServer.PrefixStorage().Ipv6Unicast().Store()

        //Store subset of IPv6 prefixes
        v6discard := bmpServer.PrefixStorage().Ipv6Unicast().Discard()
        v6discard.Exceptions().Add().
                SetIpv6Prefix("172:16:0:1::").
                SetPrefixLength(64)
            
        //To get BMP Metrics: 
        reqMetrics := gosnappi.NewMetricsRequest()
        reqMetrics.BmpServer()
        bmpMetrics, err := client.Api().GetMetrics(reqMetrics)
        ...

        // To get BMP State info ( the per peer stats/prefixes information sent by BMP Client) 
        reqStates := gosnappi.NewStatesRequest()
        reqStates.BmpServers()
        bmpState, err := client.Api().GetStates(reqStates)
    ```
    -  gNMI support added to fetch metics and states of BGP Monitoring Protocol (BMP) [models-yang](https://github.com/open-traffic-generator/models-yang/blob/main/artifacts/open-traffic-generator-bmp-server.txt).

        ```gNMI
            // metrics
            bmp-servers/bmp-server[name=*]/state/counters
            
            // states
            bmp-servers/bmp-server[name=*]/state/peer-state-database/peers
        ```

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 


## Release  v1.41.0-8
> 24th November, 2025

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.41.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.41.0/artifacts/openapi.yaml)         |
| snappi                        | [1.41.0](https://pypi.org/project/snappi/1.41.0)        |
| gosnappi                      | [1.41.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.41.0)        |
| keng-controller               | [1.41.0-8](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.486](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.41.0-5](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.41.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.41.0-8](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |


### Bug Fix(s):
* <b><i>Ixia Chassis & Appliances(Novus)</i></b>: Issue is fixed where if protocols were restarted followed by restart of previously configured flows , flow packets were not being transmitted on the wire and flow `tx` metrics stayed at `0`. This issue is specific to `Novus` load module.

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>:  Issue is fixed where for certain cases multiple consecutive API calls would fail and result in `'potential deadlock'` related messages in `keng-layer23-hw-server` logs. Now if `keng-layer23-hw-server` is stuck & busy on processing last API, future API calls will immediately fail with proper error instead of earlier `'context deadline'` error after timeout of 10 min.

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 


## Release  v1.41.0-1
> 11th November, 2025

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.41.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.41.0/artifacts/openapi.yaml)         |
| snappi                        | [1.41.0](https://pypi.org/project/snappi/1.41.0)        |
| gosnappi                      | [1.41.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.41.0)        |
| keng-controller               | [1.41.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.483](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.41.0-2](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.41.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.41.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |


### Release Features(s):
* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne) & UHD400</i></b>: Support added for BGP/BGP+ labeled IPv4/v6 unicast routes.
    - To configure single label.
    ```go
        peer.Capability().SetIpv4Mpls(true).SetIpv6Mpls(true)​
        peerRoutes := peer.​
            V4Routes().Add().SetName("peer.routes")​
        peerRoutes.Addresses().Add().SetAddress("20.20.20.1").SetPrefix(32).SetCount(2)

        peerRouteLabel := peerRoutes.MplsLabels()​
        peerRouteLabel.Labels().Add().SetStart(10000).SetStep(10)
        // This will result in prefix 20.20.20.1/32 to be sent with label 10000 and
        // prefix 20.20.20.2/32 to be sent with label 10010
    ```
    - To configure multiple labels.
    ```go
        multiMpls := peer.Capability().MultipleIpv4Mpls()​
        multiMpls.SetLabelCount(2)
        peerRoutes := peer.​
            V4Routes().Add().SetName("peer.routes")​
        peerRoutes.Addresses().Add().SetAddress("20.20.20.1").SetPrefix(32).SetCount(2)

        peerRouteLabels := peerRoutes.MplsLabels()​
        peerRouteLabels.Labels().Add().SetStart(10000)​.SetStep(10)
        peerRouteLabels.Labels().Add().SetStart(20000).SetStep(10)
        // This will result in prefix 20.20.20.1/32 to be sent with label stack 10000, 20000 and
        // prefix 20.20.20.2/32 to be sent with label stack 10010, 20020
    ```

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 

## Release  v1.40.0-15
> 24th October, 2025

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.40.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.40.0/artifacts/openapi.yaml)         |
| snappi                        | [1.40.3](https://pypi.org/project/snappi/1.40.3)        |
| gosnappi                      | [1.40.3](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.40.3)        |
| keng-controller               | [1.40.0-15](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.482](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.40.0-5](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.40.3](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.40.0-15](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.10](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.10/artifacts.tar)         |

***Note***

`gosnappi` will support go version >=v1.24 and `snappi` will support python version from `v3.8` to `v3.12`.

### Release Features(s):
* <b><i>UHD400</i></b>: Support added for capturing packets on multiple test ports.
    ```go
        // Enabling capture ports​
        enableCapture := config.Captures().Add().SetName("Capture")​
        enableCapture.SetPortNames([]string{"p1", "p2", "p3", "p4"})​

        // startCapture on enabled ports​
        for _, capture := range gosnappi.Config.Captures().Items() {​
            capturePorts = append(capturePorts, capture.PortNames()...)​
        }​
        ​
        s := gosnappi.NewControlState()​
        s.Port().Capture().SetPortNames(portNames).SetState(gosnappi.StatePortCaptureState.START)​
        client.Api().SetControlState(s, "StartCapture")​
        ​
        // Retrieve Capture​
        captureFileObj, err := os.Create(“capture_test.pcap”)​
        req := gosnappi.NewCaptureRequest().SetPortName(portName)​
        captureBytes, err := client.Api().GetCapture(req)​
        captureFileObj.Write(captureBytes)​
        pcap.OpenOffline(outCaptureFile)​
    ```​

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>:Support added for extended IPv6 routing header type 4(IPv6 SR) as Data traffic.
    ```go
        // go-snappi snippet​
        f1Eth := f1.Packet().Add().Ethernet()​
        ...
        f1Ip := f1.Packet().Add().Ipv6()​
        ...​

        // IPv6 SR Header ​
        f1ExtHdr := f1.Packet().Add().Ipv6ExtensionHeader()​
        f1SR := f1ExtHdr.Routing().SegmentRouting()​
        f1SR.SegmentsLeft().SetValue(2)​
        f1SR.LastEntry().SetValue(2)​
        f1SegList := f1SR.SegmentList()​
        f1SegList.Add().Segment().SetValue("5000:0:0:1:0:0:0:1")​
        f1SegList.Add().Segment().SetValue("1000:0:0:1:0:0:0:1")​
        ...
    ```

### Bug Fix(s): 
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where for certain scaled ISIS simulated topology configs `"context deadline exceeded"` error was being encountered on `set_config`.

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 

## Release  v1.40.0-1
> 26th September, 2025

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.40.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.40.0/artifacts/openapi.yaml)         |
| snappi                        | [1.40.0](https://pypi.org/project/snappi/1.40.0)        |
| gosnappi                      | [1.40.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.40.0)        |
| keng-controller               | [1.40.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.482](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.40.0-2](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.40.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.40.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.8](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.8/artifacts.tar)         |


### Release Features(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for `LACP` header in flow. [details](https://github.com/open-traffic-generator/models/pull/435)
    ```go
        f1Eth := flow.Packet().Add().Ethernet()
        f1Eth.Src().SetValue("00:00:00:00:00:AA")
        f1Eth.Dst().SetValue("01:80:C2:00:00:02")

        f1Lacp := flow.Packet().Add().Lacp()
        f1Lacpdu := f1Lacp.Lacpdu()

        f1LacpActor := f1Lacpdu.Actor()
        f1LacpActor.SystemPriority().SetValue(32768)
        f1LacpActor.SystemId().SetValue("00:00:00:00:00:AA")
        f1LacpActor.Key().SetValue(13)
        f1LacpActor.PortPriority().SetValue(32768)
        f1LacpActor.PortNumber().SetValue(25)
        f1LacpActor.ActorState().Activity.SetValue(1)
        f1LacpActor.ActorState().Aggregation.SetValue(1)
        f1LacpActor.ActorState().Collecting.SetValue(1)

        f1LacpPartner := f1Lacpdu.Partner()
        f1LacpPartner.SystemPriority().SetValue(32768)
        f1LacpPartner.SystemId().SetValue("00:0c:29:1e:a2:6d")
        f1LacpPartner.Key().SetValue(1)
        f1LacpPartner.PortPriority().SetValue(32768)
        f1LacpPartner.PortNumber().SetValue(1)
        f1LacpPartner.PartnerState().Distributing.SetValue(1)  
    ```

    Note: `flows[i].metrics.enable` should be set to `false`, to ensure that instrumentation data is not appended to the `LACP` PDU being transmitted on the wire.

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for fetching user specified packet slice from captured packets. [details](https://github.com/open-traffic-generator/models/pull/436)
    ```go
        // Capture Slice: get N number of packets starting from Mth packet 
        captureRequest = gosnappi.NewCaptureRequest()
        captureRequest.SetPortName("p1")
        captureRequest.Packets().Slice().Initial().SetStart(10).SetCount(50)
    ```

### Bug Fix(s): 
* <b><i>Ixia-C, UHD400</i></b>: Issue is fixed where if `devices[i].bgp.ipv4/6_interfaces[j].peers[k].capability.route_refresh` was explicitly set to `false`, the IPv6 capability would not be advertised in the BGP Open message, resulting in IPv6 routes not getting installed in this specific scenario.

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 

## Release  v1.35.0-14
> 12th September, 2025

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.35.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.35.0/artifacts/openapi.yaml)         |
| snappi                        | [1.35.0](https://pypi.org/project/snappi/1.35.0)        |
| gosnappi                      | [1.35.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.35.0)        |
| keng-controller               | [1.35.0-14](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.466](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.35.0-5](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.35.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.35.0-14](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.8](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.8/artifacts.tar)         |


### Release Features(s):
* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne) & UHD400</i></b>: Support added to set `flows[i].packet.payload` as `fixed`, `increment_byte`, `decrement_byte`, `increment_word` & `decrement_word`. [details](https://github.com/open-traffic-generator/models/pull/432)

    ```go
        flow := config.Flows().Add()
        f1Payload := flow.Payload()
        f1Payload.SetFixed(gosnappi.NewFlowPayloadFixed().SetPattern("aabbccdd").SetRepeat(false))
        //increment Payload
        f1Payload.IncrementByte()
        f1Payload.IncrementWord()
        //Decrement Payload
        f1Payload.DecrementByte()
        f1Payload.DecrementWord() 
    ```

    Note: If `flows[i].metrics.enable` is set to `true`, some part of the payload will be overwritten with instrumentation data used for tracking the flow.

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Changes in version compatibility check for IxOS installed on chassis.
    - `set_config` will now return a deprecation warning, if ports are present in the configuration connected to chassis with IxOS version `< 10.00EA`. Support for `9.xx` IxOS versions is planned to be removed in near future.
    - Support is now added for `11.10.x` and no warnings will be returned any longer when connected to chassis with up-to IxOS version `11.10.x`.


* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne) & UHD400</i></b>: Support added in `keng-controller` to store last 10 configurations in compressed format(*.tar.gz) at location `~/logs/configs` within the container.
    - Extracted configs will be in `*.pb` or `*pbtxt` (if streaming mode is enabled) format.
    - Number of last `n` configs can be controlled by a commandline option `-archive-configs=<count>` if default value of 10 configs needs to be overridden.
    - To extract  `gosnappi`/`json` config from the extracted config please use the following snippet.
        ```go
            data, _ := os.ReadFile("Set_Config_11_4th_JAN_02_15_27PM_UTC.08265.pb")
            pb := otg.Config{}
            proto.Unmarshal(data, &pb)
            otgCfg := gosnappi.NewConfig()
            otgCfg, _ = otgCfg.Unmarshal().FromProto(&pb)
            jsonCfg, _ := otgCfg.Marshal().ToJson()
            os.WriteFile("config.json", []byte(jsonCfg), 0644)
        ```

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 

## Release  v1.34.0-1 (Latest)
> 1st September, 2025

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.34.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.34.0/artifacts/openapi.yaml)         |
| snappi                        | [1.34.1](https://pypi.org/project/snappi/1.34.1)        |
| gosnappi                      | [1.34.1](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.34.1)        |
| keng-controller               | [1.34.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.465](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.34.0-3](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.34.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.34.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.8](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.8/artifacts.tar)         |


### Release Features(s):
* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne) & UHD400</i></b>: Support added for ISIS Graceful Restart(both helper & restarting roles) in planned Mode[RFC 8706](https://datatracker.ietf.org/doc/html/rfc8706#section-3.2.3). [details](https://github.com/open-traffic-generator/models/pull/431)
    - To trigger planned Graceful Restart,
        ```go
            grAction := gosnappi.NewControlAction()
            isisRestart := grAction.Protocol().Isis().InitiateGracefulRestart()
            isisRestart.SetRouterNames([]string{"isisRtr"})
            planned := isisRestart.Planned() 
            planned.SetRestartTime(30)
            planned.SetRestartAfter(20)

            if _, err := gosnappi.NewApi().SetControlAction(grAction); err != nil {
                t.Fatal(err)
            }
            
        ```


### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 

## Release  v1.33.0-34 
> 20th August, 2025

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.33.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.33.0/artifacts/openapi.yaml)         |
| snappi                        | [1.33.4](https://pypi.org/project/snappi/1.33.4)        |
| gosnappi                      | [1.33.4](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.33.4)        |
| keng-controller               | [1.33.0-34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.462](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.33.0-11](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.33.7](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.33.0-34](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.8](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.8/artifacts.tar)         |


### Release Features(s):
* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne) & UHD400</i></b>: Support added for ISIS Graceful Restart(both helper & restarting roles) in Unplanned Mode[RFC 8706]. [details](https://github.com/open-traffic-generator/models/pull/423)
    - To configure Graceful Restart,
        ```go
            isisRtr.GracefulRestart().SetHelperMode(true)
        ```
    - To trigger Unplanned Graceful Restart,
        ```go
            grAction := gosnappi.NewControlAction()
            isisRestart := grAction.Protocol()
                .Isis().InitiateRestart()
            isisRestart.SetRouterNames([]string{"isisRtr"})
                .Unplanned()
                .SetHoldingTime(30)
                .SetRestartAfter(20)

            if _, err := gosnappi.NewApi().SetControlAction(grAction); err != nil {
                t.Fatal(err)
            }
        ```
    - New metrics exposed in ISIS `get_metrics` are `gr_initiated`,`gr_succeeded`,`neighbor_gr_initiated`,`neighbor_gr_succeeded`.
    - New `get_states` option `isis_adjacencies` is introduced to access adjacency information per ISIS neighbor including received Graceful Restart TLV.

* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne) & UHD400</i></b>: gNMI support added to fetch `gr-initiated`,`gr-succeeded`,`neighbor-gr-initiated`,`neighbor-gr_succeeded` and `adjacencies` for ISIS.
    ```gNMI
    // To fetch ISIS gr-initiated,gr-succeeded,neighbor-gr-initiated,neighbor-gr_succeeded counters
    isis-routers/isis-router[name=*]/state/counters

    // To fetch ISIS adjacencies state
    isis-routers/isis-router[name=*]/state/adjacencies/state/adjacencies[neighbor-system-id=*][interface-name=*]/state
    ```

    Note: `featureprofiles` users needs to sync to latest otherwise retrieval of OTG ISIS counters/state using gNMI might give incorrect results.

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Version compatibility check added for IxOS installed on chassis.
    - `set_config` will now return error, if ports are present in the configuration connected to chassis with IxOS version `< 9.20EA`.
    - `set_config` will now return warning, if ports are present in the configuration connected to chassis with IxOS version `> 10.80EA`.

* <b><i>Snappi</i></b>: Support added to set `maximum_receive_buffer_size`  and `chunk_size` in `MB` for gRPC streaming API creation.
    ```py
        grpc_api = snappi.api(location="localhost:40051",
                          transport=snappi.Transport.GRPC)

        grpc_api.enable_grpc_streaming = True
        grpc_api.chunk_size = 2 # 2 MB instead of default 4 MB

        grpc_api.maximum_receive_buffer_size = 10 # 10 MB instead of default 4 MB
        
    ```
    Note: `gosnappi` already supports both feature.

### Bug Fix(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where prefix of “0x” was provided in value or mask fields for capture filter was resulting in incorrect capture filter getting set.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where input value & mask for capture filter were not working as expected for some fields which were not byte aligned (example: `vlan.cfi`).
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where the value in the capture filter was provided in short form without the leading Zero(s), then value was incorrectly set during filter matching. Example a value of "1" was being interpreted as "0x10" instead of expected "0x01" for a 1-byte field.
* <b><i>Ixia-C</i></b>: Issue is fixed where prefix of “0x” was provided in value or mask fields for capture filter was resulting in runtime error in set_config. 
* <b><i>Ixia-C</i></b>: Issue is fixed where capture filter for `vlan.protocol` field was not working.


### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 

## Release  v1.33.0-1
> 18th July, 2025

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.33.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.33.0/artifacts/openapi.yaml)         |
| snappi                        | [1.33.0](https://pypi.org/project/snappi/1.33.0)        |
| gosnappi                      | [1.33.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.33.0)        |
| keng-controller               | [1.33.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.461](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.33.0-3](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.33.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.33.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.8](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.8/artifacts.tar)         |


### Release Features(s):
* <b><i>Ixia-C & UHD400</i></b>: Support added for ISIS Graceful Restart(both helper & restarting roles) in Unplanned Mode[RFC 8706]. [details](https://github.com/open-traffic-generator/models/pull/423)
    - To configure Graceful Restart,
        ```go
            isisRtr.GracefulRestart().SetHelperMode(true)
        ```
    - To trigger Unplanned Graceful Restart,
        ```go
            grAction := gosnappi.NewControlAction()
            isisRestart := grAction.Protocol()
                .Isis().InitiateRestart()
            isisRestart.SetRouterNames([]string{"isisRtr"})
                .Unplanned()
                .SetHoldingTime(30)
                .SetRestartAfter(20)

            if _, err := gosnappi.NewApi().SetControlAction(grAction); err != nil {
                t.Fatal(err)
            }
        ```
    - New metrics exposed in ISIS `get_metrics` are `gr_initiated`,`gr_succeeded`,`neighbor_gr_initiated`,`neighbor_gr_succeeded`.
    - New `get_states` option `isis_adjacencies` is introduced to access adjacency information per ISIS neighbor including received Graceful Restart TLV.
    
    Note: gNMI support will be available in subsequent sprint.

* <b><i>UHD400</i></b>:Support added for adding/deleting traffic flows without having to restart protocol separately from protocols.
    - Append Config​
    ```go
        ca := gosnappi.NewConfigAppend()​
        flow := ca.ConfigAppendList().Add().Flows().Add()​
        ... // add more flows and associated properties
        client.AppendConfig(ca)
    ```
    - Delete Config
    ```go
        cd := gosnappi.NewConfigDelete()​
        flowsToDelete := []string{}
        flowsToDelete := append(flowsToDelete, flowName)
        ...​ // add list of flow names to be deleted
        cd.ConfigDeleteList().Add().SetFlows(flowsToDelete)​
        client.DeleteConfig(cd)​
    ```

### Bug Fix(s):
* <b><i>Ixia-C</i></b>: Issue is fixed where, if Tx and Rx endpoints of a flow was terminating in different ports of a single multinic pod/container with `auto` dest mac enabled, intermittently <i>"error starting tx port ...: unsuccessful Response: MAC address resolution failed for IP..."</i> was being seen during start transmit despite proper ARP/ND resolution.


### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 

## Release  v1.32.0-1
> 1st July, 2025

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.32.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.32.0/artifacts/openapi.yaml)         |
| snappi                        | [1.32.0](https://pypi.org/project/snappi/1.32.0)        |
| gosnappi                      | [1.32.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.32.0)        |
| keng-controller               | [1.32.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.457](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.32.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.32.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.32.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.7](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.7/artifacts.tar)         |


### Release Features(s):
* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne), UHD400</i></b>:Support added to enable communication between snappi/gosnappi client and `keng-controller` in streaming mode.
    - User needs to enable grpc streaming while creating connection with `keng-controller`.
    ```go
    api := gosnappi.NewApi()​
    grpcTransport := api.NewGrpcTransport().​
    SetClientConnection(conn).​
    SetRequestTimeout(30 * time.Second)​
    grpcTransport.SetLocation(addr).EnableGrpcStreaming().SetStreamChunkSize(100)​ // max 100 MB per chunk
    ```
    Note: 
        - If `StreamChunkSize` is not explicitly specified in streaming mode, default chunk size of 4 MB will be used.
        - By default client will communicate in non-streaming mode as earlier.



### Bug Fix(s):
* <b><i>Ixia-C, UHD400</i></b>: Issue is fixed where, for iBGP sessions, if `as-path` segments were explicitly specified for a route, the local AS was being incorrectly prepended to the transmitted as-path, resulting in the DUT dropping the route.


### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 

## Release  v1.31.0-6
> 14th June, 2025

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.31.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.31.0/artifacts/openapi.yaml)         |
| snappi                        | [1.31.0](https://pypi.org/project/snappi/1.31.0)        |
| gosnappi                      | [1.31.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.31.0)        |
| keng-controller               | [1.31.0-6](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.453](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.31.0-4](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.31.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.31.0-6](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.7](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.7/artifacts.tar)         |


### Release Features(s):
* <b><i>Ixia-C</i></b>:Support added for adding/deleting traffic flows without having to restart protocol separately from protocols.
    - Append Config​
    ```go
        ca := gosnappi.NewConfigAppend()​
        flow := ca.ConfigAppendList().Add().Flows().Add()​
        ... // add more flows and associated properties
        client.AppendConfig(ca)
    ```
    - Delete Config
    ```go
        cd := gosnappi.NewConfigDelete()​
        flowsToDelete := []string{}
        flowsToDelete := append(flowsToDelete, flowName)
        ...​ // add list of flow names to be deleted
        cd.ConfigDeleteList().Add().SetFlows(flowsToDelete)​
        client.DeleteConfig(cd)​
    ```

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 

## Release  v1.31.0-3
> 2nd June, 2025

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.31.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.31.0/artifacts/openapi.yaml)         |
| snappi                        | [1.31.0](https://pypi.org/project/snappi/1.31.0)        |
| gosnappi                      | [1.31.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.31.0)        |
| keng-controller               | [1.31.0-3](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.453](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.31.0-3](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.31.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.31.0-3](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.7](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.7/artifacts.tar)         |


### Release Features(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>:Support added for adding/deleting traffic flows without having to restart protocol separately from protocols.
    - Append Config​
    ```go
        ca := gosnappi.NewConfigAppend()​
        flow := ca.ConfigAppendList().Add().Flows().Add()​
        ... // add more flows and associated properties
        client.AppendConfig(ca)
    ```
    - Delete Config
    ```go
        cd := gosnappi.NewConfigDelete()​
        flowsToDelete := []string{}
        flowsToDelete := append(flowsToDelete, flowName)
        ...​ // add list of flow names to be deleted
        cd.ConfigDeleteList().Add().SetFlows(flowsToDelete)​
        client.DeleteConfig(cd)​
    ```

### Bug Fix(s):
* <b><i>Ixia-C, UHD400</i></b>: Issue is fixed where multi-port LAG/LACP configurations would result in context deadline failures for 
`set_config` API and rapid memory consumption increase for the protocol-engine container in the test pod. This would also result in huge amount of logs to be generated causing docker logs output to be overwritten.
* <b><i>Ixia-C, UHD400</i></b>: Issue is fixed where `set_control_state.protocol.all.state=start` was failing for LLDP in multinic port setup with error similar to <i>"Protocol service for port \"port2\" is not registered".</i>
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where `set_control_state.traffic.flow_transmit.state=stop` was resulting in the flow not getting stopped properly when flow names containing "." were explicitly specified.

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.28.0-45
> 19th May, 2025

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.28.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.28.0/artifacts/openapi.yaml)         |
| snappi                        | [1.28.2](https://pypi.org/project/snappi/1.28.2)        |
| gosnappi                      | [1.28.2](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.28.2)        |
| keng-controller               | [1.28.0-45](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.450](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.28.0-14](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.28.4](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.28.0-45](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.7](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.7/artifacts.tar)         |


### Note: 
Users of `featureprofiles` must update to latest where `ondatra` is updated to `v0.9.1`, otherwise erroneous behavior is possible when fetching flow stats using gNMI due to addition of `in/out-l1-rate`.

### Release Features(s):
* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne), UHD400</i></b>:Support added for ISIS Simulated Topology Secondary Link.
    ```go
        ethernet.Connection().SimulatedLink().​
            SetLinkType(gosnappi.EthernetSimulatedLinkLinkType.SECONDARY).​
            SetRemoteSimulatedLink(remoteSecondaryEthName)​
    ```
    - Please refer to previous release note for more details on Simulated link configuration.
* <b><i>UHD400</i></b>: Egress tracking is now supported for MPLS inner header fields when encapsulated inside UDP/TCP.
  ```go
      //egress tracking
      f1.EgressPacket().Add().Ethernet()
      f1.EgressPacket().Add().Ipv4()
      f1.EgressPacket().Add().Udp()
      f1.EgressPacket().Add().Mpls()
      mplsLabelTracking := f1.EgressPacket().Add().Mpls()
      tr1 := mplsLabelTracking.Label().MetricTags().Add()
      tr1.SetName("MplsLabelEgressTracking")
      tr1.SetOffset(17)
      tr1.SetLength(3)
  ```
* <b><i>Ixia-C</i></b>: gNMI support added for `tx/rx_rate_bps` in `flow_metrics`.
    ```sh
        # flow Tx rate in bits per second
        flows/flow[name=*]/state/out-rate

        # flow Rx rate in bits per second
        flows/flow[name=*]/state/in-rate
    ```
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: gNMI support added for `tx/rx_l1_rate_bps` in `flow_metrics`.
    ```sh
        # flow Tx L1 rate in bits per second
        flows/flow[name=*]/state/out-l1-rate

        # flow L1 Rx rate in bits per second
        flows/flow[name=*]/state/in-l1-rate
    ```

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 

## Release  v1.28.0-33
> 7th May, 2025

### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.28.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.28.0/artifacts/openapi.yaml)         |
| snappi                        | [1.28.2](https://pypi.org/project/snappi/1.28.2)        |
| gosnappi                      | [1.28.2](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.28.2)        |
| keng-controller               | [1.28.0-33](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.448](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.28.0-10](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.28.3](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.28.0-33](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.6](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.6/artifacts.tar)         |


### Release Features(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for `tx/rx_rate_bps` in `flow_metrics`.

    ```sh
        # flow Tx rate in bits per second
        flows/flow[name=*]/state/out-rate

        # flow Rx rate in bits per second
        flows/flow[name=*]/state/in-rate
    ```

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for `tx/rx_l1_rate_bps` in `flow_metrics`.
    Note: This is not yet supported while fetching flow metrics using gNMI.

* <b><i>UHD400</i></b>:Support added for single MPLS header in flows [Segment Routing, Static MPLS & MPLSoUDPoIPv4].
    ```go
        f1Eth := f1.Packet().Add().Ethernet()​
        ...​
        f1Mpls := f1.Packet().Add().Mpls()​
        f1Mpls.Label().SetValue(100)​​​
    ```
    Notes:
        1. UDP checksum is always zero which can result in failure for UDP over IPv6 tunneling use-cases.
        2. TCP checksum is always zero which can result in failure for tunneling use-cases.
        3. Egress Tracking on MPLS label header is not supported.

### Bug Fix(s)
* <b><i>Ixia-C</i></b>: Issue is fixed where MPLS over GRE in flows was resulting in malformed packets to be transmitted.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where OSPFv2 DB Descriptor PDUs were carrying MTU value as zero resulting OSPFv2 sessions to be stuck in ExStart state with certain DUTs.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where flow transmit state wouldn't move to `stopped` unless `flow_transmit.stop` was explicitly executed for fixed duration flows.


### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 

## Release  v1.28.0-6
> 18th April, 2025

#### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.28.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.28.0/artifacts/openapi.yaml)         |
| snappi                        | [1.28.2](https://pypi.org/project/snappi/1.28.2)        |
| gosnappi                      | [1.28.2](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.28.2)        |
| keng-controller               | [1.28.0-6](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.448](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.28.0-6](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.28.2](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.28.0-6](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.5](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.5/artifacts.tar)         |


### Release Features(s):
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for OSPFv3. [details](https://github.com/open-traffic-generator/models/pull/401)

    ```go
        ospfv3Router := device1.Ospfv3()
        ospfv3Router.RouterId().SetCustom("1.1.1.1")

        ospfv3RouterInstance := ospfv3Router.Instances().Add().
                SetName("Ospfv3RtrInstance").
                SetStoreLsa(true)

        intf := ospfv3RouterInstance.Interfaces().Add().
                        SetName("Ospfv3Intf").
                        SetIpv6Name("Ipv6Intf1")
        intf.Area().SetId(0)
        intf.NetworkType().PointToPoint()

        ospfv3Route := ospfv3RouterInstance.V6Routes().
                                Add().
                                SetName("Ospfv3Route1")
        ospfv3Route.
                Addresses().
                Add().
                SetAddress("11::1").
                SetPrefix(64).
                SetCount(100).
                SetStep(2)
    ```
    - OSPFv3 Learned LSAs can be fetched by the following.
    ```go
        req := gosnappi.NewStatesRequest()
        req.Ospfv3Lsas().SetRouterNames(routerNames)
        res, err := client.GetStates(req)
    ```
    - OSPFv3 metrics can be fetched by the following.
    ```go
        req := gosnappi.NewMetricsRequest()
        reqOspf := req.Ospfv3()
        reqOspf.SetRouterNames(routerNames)
    ```
* <b><i>UHD400, Ixia Chassis & Appliances(Novus, AresOne)</i></b>:Support added for start/stop on specific flows.
    ```go
        cs := gosnappi.NewControlState()​
        cs.Traffic().FlowTransmit().
            SetState(gosnappi.StateTrafficFlowTransmitState.START/STOP).
            SetFlowNames([]string{flow1, flow2 .. flowN})​
    ```
* <b><i>Ixia-C, UHD400, Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for configuring flows to be transmitted for a fixed duration.
    ```go
        flow := config.Flows().Add()
		flow.Duration().FixedSeconds().SetSeconds(5)
    ```
* <b><i>Ixia Chassis & Appliances(Novus, AresOne), UHD400</i></b>: gNMI support added to retrieve some new ISIS TLVs related to ISIS segment routing. [More Details](https://github.com/open-traffic-generator/models-yang/pull/41)
  - router-capabilities TLV
  - adjacency-sid sub TLVs in extended-is-reachability
  - prefix-sid sub TLVs in extended-ipv4-reachability
  - prefix-sid sub TLVs in ipv6-reachability

  ```gNMI
      isis-routers/isis-router[name=*]/state/link-state-database
  ```
  Note: Please update featureprofiles/ondatra to latest if the setup is upgraded to this build, otherwise gnmi failures might be seen while fetching isis link-state-database.
* <b><i>snappi</i></b>: Support is added for `grpcio` <= 1.59.5 [earlier supported till <=1.59.0].
  Note: As of now, we are unable to upgrade to higher version of `grpcio` to continue providing support for python versions 3.6 and 3.7.
### Bug Fix(s)
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where ISIS `get_states` was returning only one set of learned LSPs for L1+L2 LSP advertisements.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where for certain scenarios `flow_metrics.bytes_tx` was returning incorrect values[same as `bytes_rx`].
* <b><i>Ixia-C</i></b>: Issue is fixed where the protocol-engine container would restart in certain scenarios, especially when run in bare metal setups with a large number of cores in multi-nic mode, and the test would be run immediately or within a short interval after the container/topology had come up.

### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.24.0-15
> 29th March, 2025

#### Build Details

| Component                     | Version       |
|-------------------------------|---------------|
| Open Traffic Generator API    | [1.24.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.24.0/artifacts/openapi.yaml)         |
| snappi                        | [1.24.0](https://pypi.org/project/snappi/1.24.0)        |
| gosnappi                      | [1.24.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.24.0)        |
| keng-controller               | [1.24.0-15](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)    |
| ixia-c-traffic-engine         | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)       |
| keng-app-usage-reporter       | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)      |
| ixia-c-protocol-engine        | [1.00.0.443](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)    | 
| keng-layer23-hw-server        | [1.24.0-5](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)    |
| keng-operator                 | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)        | 
| otg-gnmi-server               | [1.24.2](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)         |
| ixia-c-one                    | [1.24.0-15](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)         |
| UHD400                        | [1.5.5](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.5/artifacts.tar)         |


# Release Features(s):
* <b><i>Ixia-C, UHD400, Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for ISIS Segment Routing for  Emulated and Simulated ISIS Routers.
    - To configure Router Capability with Segment Routing in `devices[i].isis.segment_routing.router_capability` use the following snippet.
    ```go
        srCap := rtrCap.SrCapability()​
        srCap.Flags().SetIpv4Mpls(true).SetIpv6Mpls(true)​
        srCap.SrgbRanges().Add().SetStartingSid(uint32(srStartingSid)).SetRange(uint32(srRange))​
    ```
    - To configure routes with Node-SID or Prefix-SID under `devices[i].isis.v4/6_routes[j].prefix_sids[0]` use the following snippet.
    ```go
        isisV4Route.PrefixSids().Add().​
            SetSidIndex(sidOffset).​
            SetRFlag(true).​
            SetNFlag(true).​
            SetPFlag(true).​
            SetAlgorithm(1)​
    ```
    - To configure Adjacency-SID under `devices[i].isis.interfaces[0].adjacency_sids[j]` use the following snippet.
    ```go
        isisInterface.AdjacencySids().Add().​
	        SetSidIndex(sidOffset).​
	        SetPFlag(true).
            SetWeight(10)​
    ```
    - To configure traffic using Segment Routing MPLS Labels use the following snippet.
    ```go
        eth := flow.Packet().Add().Ethernet()​
        eth.Src().SetValue(ethIntf.Mac())​
        eth.Dst().Auto()​
        mpls := flow.Packet().Add().Mpls()​
        mpls.Label().SetValue(uint32(900010))​ // Set the Segment Routing MPLS Label to which traffic has to be steered.​
    ```
    Note: MPLS headers in flows is not yet supported for UHD400.

    - To configure ISIS on simulated routers, please refer to previous release notes.

* <b><i>UHD400</i></b>: Support added to send flows over DHCPv4/6 endpoints.
  ```go
    clientToServerFlow := config.Flows().Add()
    clientToServerFlow.SetName(flowName).
      TxRx().Device().
      SetTxNames([]string{"p1d1dhcpv4_1"}).
      SetRxNames([]string{"p2d1ipv4"})
    clientToServerFlowIp := f1.Packet().Add().Ipv4()
    // will be populated automatically by the DHCP Client with the the dynamically allocated IP.
    clientToServerFlowIp.Src().Auto().Dhcp()
    …
    // will be populated automatically by the DHCP Server with the the dynamically allocated IP to DHCP client 
    serverToClientFlowIp.Dst().Auto().Dhcp()
  ```

* <b><i>Ixia-C, UHD400, Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added in RSVP-TE Egress emulation to automatically respond to a Path message with Label Recording Desired flag set in Session Attribute with a RRO in the Resv message with corresponding Label Sub Object included.  
    - User needs to set the following flag `devices[i].rsvp.lsp_ipv4_interfaces[j].p2p_ingress_ipv4_lsps[k].session_attribute.label_recording_desired`.



### Bug Fix(s)
* <b><i>UHD400</i></b>: Issue is fixed non default VLAN wiring was not working properly, resulting in ARP/ND failures.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where Label Sub Objects were not being returned correctly for RSVP-TE learned information (`rsvp_lsps[i].rros[k].reported_label`) 
* <b><i>Ixia-C, UHD400</i></b>: Issue is fixed where fetching ISIS learned information containing LSPs with Router Capability without any Segment Routing Sub TLV would result in an error <i>"grpc: failed to unmarshal the received message: proto: cannot parse invalid wire-format data"</i> in certain conditions.


#### Known Issues
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets. 


## Release  v1.24.0-4
> 7th March, 2025

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [1.24.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.24.0/artifacts/openapi.yaml) |
| snappi                     | [1.24.0](https://pypi.org/project/snappi/1.24.0)                                                                                              |
| gosnappi                   | [1.24.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.24.0)                                                        |
| keng-controller            | [1.24.0-4](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                         |
| ixia-c-traffic-engine      | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                  |
| keng-app-usage-reporter    | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                                 |
| ixia-c-protocol-engine     | [1.00.0.438](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                                |
| keng-layer23-hw-server     | [1.24.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                  |
| keng-operator              | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                             |
| otg-gnmi-server            | [1.24.2](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                           |
| ixia-c-one                 | [1.24.0-4](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                             |
| UHD400                     | [1.5.3](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.3/artifacts.tar)                                    |

# Release Features(s):

* <b><i>Ixia-C & UHD400</i></b>: Support added for ISIS Simulated Topology. [More Details](https://github.com/open-traffic-generator/models/pull/327)

  - Configuration for ISIS attributes for newly introduced simulated routers are identical to configuration for currently supported directly connected emulated routers.
  - `devices[i].ethernets[j].connection.simulated_link` is introduced to create a simulated ethernet connection to build a Simulated Topology.

  ```go
    simulatedRouterEthernet := simulatedRouter.Ethernets().Add().
                SetName("simRtrEth").
                SetMac("00:00:11:02:02:02")
    simulatedRouterEthernet.Connection().SimulatedLink().SetRemoteSimulatedLink("connRtrSimEth")

    connectedRouterSimulatedEthernet := connectedRouter.Ethernets().Add().
                SetName("connRtrSimEth").
                SetMac("00:00:01:01:01:01")
    connectedRouterSimulatedEthernet.Connection().SimulatedLink().SetRemoteSimulatedLink("simRtrEth")
  ```

  - BGP/BGP+/RSVP-TE can also be configured on loopback interfaces on the simulated devices.
    Note: `get_metrics/states` APIs are only applicable for the connected emulated routers and not for the simulated routers.
* <b><i>Ixia-C & UHD400</i></b>: Support added for ISIS Segment Routing for emulated ISIS routers.

  - To configure Router Capability with Segment Routing in `devices[i].isis.segment_routing.router_capability` use the following snippet.

  ```go
      srCap := rtrCap.SrCapability()
      srCap.Flags().SetIpv4Mpls(true).SetIpv6Mpls(true)
      srCap.SrgbRanges().Add().SetStartingSid(uint32(srStartingSid)).SetRange(uint32(srRange))
  ```

  - To configure routes with Node-SID or Prefix-SID under `devices[i].isis.v4/6_routes[j].prefix_sids[0]` use the following snippet.

  ```go
      isisV4Route.PrefixSids().Add().
          SetSidIndex(sidOffset).
          SetRFlag(true).
          SetNFlag(true).
          SetPFlag(true).
          SetAlgorithm(1)
  ```

  - To configure Adjacency-SID under `devices[i].isis.interfaces[0].adjacency_sids[j]` use the following snippet.

  ```go
      isisInterface.AdjacencySids().Add().
          SetSidIndex(sidOffset).
          SetPFlag(true).
          SetWeight(10)
  ```

  - To configure traffic using Segment Routing MPLS Labels use the following snippet.

  ```go
      eth := flow.Packet().Add().Ethernet()
      eth.Src().SetValue(ethIntf.Mac())
      eth.Dst().Auto()
      mpls := flow.Packet().Add().Mpls()
      mpls.Label().SetValue(uint32(900010)) // Use the Segment Routing MPLS Label to which traffic has to be steered.
  ```

  Note: MPLS headers in flows is not yet supported for UHD400.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne), UHD400</i></b>: gNMI support added to retrieve timestamp of the last link state change event of the test port. [More Details](https://github.com/open-traffic-generator/models-yang/pull/40)

  ```gNMI
      ports/port[name=*]/state/last-change
  ```
  Note: Please update featureprofiles/ondatra to latest if the setup is upgraded to this build, otherwise gnmi failures might be seen while fetching port metrics.

### Bug Fix(s)

* <b><i>Ixia-C & UHD400</i></b>:  Issue is fixed where DHCPv6 was intermittently crashing on stop.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Non default virtual wiring configuration can result in ARP failures and traffic loss due to dropped packets on the rx path.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.20.0-8

> 26th February, 2025

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [1.20.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.20.0/artifacts/openapi.yaml) |
| snappi                     | [1.20.0](https://pypi.org/project/snappi/1.20.0)                                                                                              |
| gosnappi                   | [1.20.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.20.0)                                                        |
| keng-controller            | [1.20.0-8](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                         |
| ixia-c-traffic-engine      | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                  |
| keng-app-usage-reporter    | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                                 |
| ixia-c-protocol-engine     | [1.00.0.431](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                                |
| keng-layer23-hw-server     | [1.20.0-2](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                  |
| keng-operator              | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                             |
| otg-gnmi-server            | [1.20.2](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                           |
| ixia-c-one                 | [1.20.0-8](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                             |
| UHD400                     | [1.5.3](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.3/artifacts.tar)                                    |

### Bug Fix(s)

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where on running a test with a large number of `replay_updates` multiple times would cause a PCPU out of memory crash, resulting in `<i>`"context deadline"`</i>` error on `set_config` or `set_control_state.protocol.start`.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Non default virtual wiring configuration can result in ARP failures and traffic loss due to dropped packets on the rx path.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.20.0-6

> 11th February, 2025

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [1.20.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.20.0/artifacts/openapi.yaml) |
| snappi                     | [1.20.0](https://pypi.org/project/snappi/1.20.0)                                                                                              |
| gosnappi                   | [1.20.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.20.0)                                                        |
| keng-controller            | [1.20.0-6](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                         |
| ixia-c-traffic-engine      | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                  |
| keng-app-usage-reporter    | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                                 |
| ixia-c-protocol-engine     | [1.00.0.431](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                                |
| keng-layer23-hw-server     | [1.20.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                  |
| keng-operator              | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                             |
| otg-gnmi-server            | [1.20.2](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                           |
| ixia-c-one                 | [1.20.0-6](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                             |
| UHD400                     | [1.5.3](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.3/artifacts.tar)                                    |

# Release Features(s)

* <b><i>UHD400</i></b>: Support added to retrieve timestamp of the last link state change event of the test port. [More Details](https://github.com/open-traffic-generator/models/pull/398)
  - This can be retrieved by accessing `port_metrics[i].last_change`.

    Note:

    - Test ports and DUT must be time synced to the same time source if link state change timestamps need to be co-related.

### Bug Fix(s)

* <b><i>Ixia-C & UHD400</i></b>: For certain asymmetric configurations of BGPv4/v6 `replay_updates` with a large number of updates, `set_config` or `set_control_state.protocol.start` would result in the protocol-engine container to get stuck and ultimately result in `context_deadline_exceeded` error and subsequent actions to not return a response. This issue is fixed.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.19.0-18

> 24th January, 2025

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [1.19.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.19.0/artifacts/openapi.yaml) |
| snappi                     | [1.19.0](https://pypi.org/project/snappi/1.19.0)                                                                                              |
| gosnappi                   | [1.19.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.19.0)                                                        |
| keng-controller            | [1.19.0-18](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                        |
| ixia-c-traffic-engine      | [1.8.0.245](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                  |
| keng-app-usage-reporter    | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                                 |
| ixia-c-protocol-engine     | [1.00.0.426](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                                |
| keng-layer23-hw-server     | [1.19.0-9](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                  |
| keng-operator              | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                             |
| otg-gnmi-server            | [1.19.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                           |
| ixia-c-one                 | [1.19.0-18](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                            |
| UHD400                     | [1.5.1](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.1/artifacts.tar)                                    |

# Release Features(s)

* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for GUEv1 IPv4/v6 over UDP traffic.

  ```go
      f1Ip1 := f1.Packet().Add().Ipv4()
      f1Ip1.Src().SetValue("1.1.1.1")
      f1Ip1.Dst().SetValue("1.1.1.2")
    
      f1Udp := f1.Packet().Add().Udp()
      f1Udp.SrcPort().SetValue(30000)
      f1Udp.DstPort().SetValue(6080)
      // IPv4 Over UDP
      f1Ip2 := f1.Packet().Add().Ipv4()
      f1Ip2.Src().SetValues([]string{
          "2.2.2.1",
          "2.2.2.2",
          "2.2.2.3",
          "2.2.2.4",
      })
      f1Ip2.Dst().SetValue("3.3.3.1")
  ```
* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for MPLS Over UDP traffic.

  ```go
      //udp Dst port as 6635
      f1Udp := f1.Packet().Add().Udp()
      f1Udp.DstPort().SetValue(6635)
      f1Udp.SrcPort().SetValue(65530)
      //mpls over udp
      f1Mpls1 := f1.Packet().Add().Mpls()
      f1Mpls1.Label().SetValue(10001)
      f1Mpls1.BottomOfStack().SetValue(0)
      f1Mpls2 := f1.Packet().Add().Mpls()
      f1Mpls2.Label().SetValue(10011)
      //ipv4 over mpls over udp
      f1MplsIp := f1.Packet().Add().Ipv4()
      f1MplsIp.Dst().SetValues([]string{
          "20.20.20.1",
          "20.20.20.2",
          "20.20.20.3",
          "20.20.20.4",
      })
      f1MplsIp.Src().SetValue("10.10.10.1")
  ```

  Note: MPLS Over UDP with DTLS is not supported.
* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Egress tracking is now supported for UDP, TCP(src/dst port fields), MPLS and IPv4/v6 inner header fields when encapsulated inside UDP/TCP.

  ```go
      //egress tracking
      f1.EgressPacket().Add().Ethernet()
      f1.EgressPacket().Add().Ipv4()
      f1.EgressPacket().Add().Udp()
      f1.EgressPacket().Add().Mpls()
      mplsLabelTracking := f1.EgressPacket().Add().Mpls()
      tr1 := mplsLabelTracking.Label().MetricTags().Add()
      tr1.SetName("MplsLabelEgressTracking")
      tr1.SetOffset(17)
      tr1.SetLength(3)
  ```

### Bug Fix(s)

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where configs with RSVP and multiple Loopback interfaces was throwing error similar to `"loopback p2.d2.lo and lo.d not compatible"` on `set_config`.
* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue where config with large number of route ranges was causing error similar to `"grpc: received message larger than max (114278270 vs. 104857600)"` on `set_config` is fixed by increasing the default gRPC receive buffer size to 1GB.
  - Note that for Ixia Chassis & Appliances(Novus, AresOne) the buffer can now be controlled by setting the environment variable of `keng-controller` as given below.
    ```sh
        command:
            ...
            - "--grpc-max-msg-size"
            - "500"
    ```
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where `set_config` was throwing error if Traffic Engineering was enabled for ISIS interface, but Priority BandWidths were not explicitly specified.
* <b><i>Ixia-C, UHD400</i></b>: Issue is fixed where DHCPv4 was intermittently crashing on stop.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where OSPFv2 Router Ids were not getting set properly when multiple OSPFv2 Routers were configured on a port.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.19.0-5

> 23rd December, 2024

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [1.19.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.19.0/artifacts/openapi.yaml) |
| snappi                     | [1.19.0](https://pypi.org/project/snappi/1.19.0)                                                                                              |
| gosnappi                   | [1.19.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.19.0)                                                        |
| keng-controller            | [1.19.0-5](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                         |
| ixia-c-traffic-engine      | [1.8.0.241](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                  |
| keng-app-usage-reporter    | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                                 |
| ixia-c-protocol-engine     | [1.00.0.424](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                                |
| keng-layer23-hw-server     | [1.19.0-5](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                  |
| keng-operator              | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                             |
| otg-gnmi-server            | [1.19.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                           |
| ixia-c-one                 | [1.19.0-5](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                             |
| UHD400                     | [1.5.1](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.1/artifacts.tar)                                    |

# Release Features(s)

* <b><i>Ixia-C</i></b>: Support added to send flows over DHCPv6 endpoints.

  ```go
    f1 := config.Flows().Add()
    f1.SetName(flowName).
      TxRx().Device().
      SetTxNames([]string{"p1d1dhcpv6_1"}).
      SetRxNames([]string{"p2d1ipv6"})
    f1Ip := f1.Packet().Add().Ipv6()
    // will be populated automatically with the the dynamically allocated Ip to DHCP client
    f1Ip.Src().Auto().Dhcp()
    …
    f2Ip.Dst().Auto().Dhcp()
  ```
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added to retrieve timestamp of the last link state change event of the test port. [More Details](https://github.com/open-traffic-generator/models/pull/398)

  - This can be retrieved by accessing `port_metrics[i].last_change`.

    Note:

    - As mentioned in the `Known Issues`, ports being used in the tests must be rebooted once after upgrading to the latest version of `keng-layer23-hw-server`.
    - Test ports and DUT must be time synced to the same time source if link state change timestamps need to be co-related.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for RSVP over ISIS Simulated Topology.

  ```go
    // Create RSVP neighbor on interface connected to DUT.
    // Note that get_states and get_metrics are supported only for the connected RSVP neighbors.
    p2RsvpNeighbor := p2d1.Rsvp().SetName("p2RsvpNbr")
    p2RsvpNeighbor.Ipv4Interfaces().
            Add().SetIpv4Name(p2d1Ipv4.Name()).
            SetNeighborIp(p2d1Ipv4.Gateway())

    // Create RSVP ingress LSPs on the loopback behind the simulated topology.
    fromLoRsvpIngress := fromLoRsvpLsp.P2PIngressIpv4Lsps().Add().SetName("ingressLsp")
    fromLoRsvpIngress.SetRemoteAddress("1.1.1.1").SetTunnelId(100)

    // Create RSVP egress endpoint on the loopback behind the simulated topology.
    toLoRsvpLsp := toLoRsvpPeer.LspIpv4Interfaces().Add().SetIpv4Name("loopback")
    toLoRsvpLspEgress := toLoRsvpLsp.P2PEgressIpv4Lsps().SetName("egressLsp")

    // Note: for TE SPF to work properly on DUT, ensure you have added TrafficEngineering to all ISIS interfaces.
    te = p2d1IsisIntf.TrafficEngineering().Add().SetMetricLevel(10)
    te.PriorityBandwidths().
            SetPb0(125000000).
            ...
            SetPb7(125000000)
  ```

### Bug Fix(s)

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where `set_config` was failing with the error `"BgpIPRouteRange is missing"` when IPv4 routes with IPv6 next-hops (RFC5549) was configured.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where `get_states` on `bgpv4/6_prefixes` was returning error `"Error occurred while fetching bgp_prefix states:Length cannot be less than zero. (Parameter 'length')"` if the prefix contained `as_path` with multiple segments.
* <b><i>Ixia-C, UHD400</i></b>: Issue is fixed where `get_states` for `isis` was returning IPv6 prefixes in upper case causing prefix match for IPv6 prefixes to fail in tests.
* <b><i>Ixia-C</i></b>: Issue is fixed where `set_config` was failing with error `"Error occurred while setting Traffic config (Layer1 only) for user common:Error fetching stats for port port9: unsuccessful Response: Port 7 is not added"` when the traffic engine was deployed in multi nic mode (e.g. for lag setups with 8 ports).
* <b><i>Ixia-C</i></b>: Issue is fixed where the traffic engine was crashing on deployment using a single cpu core (`--cpuset-cpus="0-1"`).
* <b><i>VM Licensing</i></b>: Issue is fixed for users using the VM License Server where,  after a reboot, license-server VM serving multiple keng-controller(s) did not come up and tests running with those controller(s) started failing.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.17.0-9

> 29th November, 2024

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [1.17.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.17.0/artifacts/openapi.yaml) |
| snappi                     | [1.17.0](https://pypi.org/project/snappi/1.17.0)                                                                                              |
| gosnappi                   | [1.17.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.17.0)                                                        |
| keng-controller            | [1.17.0-9](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                         |
| ixia-c-traffic-engine      | [1.8.0.193](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                  |
| keng-app-usage-reporter    | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                                 |
| ixia-c-protocol-engine     | [1.00.0.419](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                                |
| keng-layer23-hw-server     | [1.17.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                  |
| keng-operator              | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                             |
| otg-gnmi-server            | [1.14.18](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                          |
| ixia-c-one                 | [1.17.0-9](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                             |
| UHD400                     | [1.5.1](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.1/artifacts.tar)                                    |

# Release Features(s)

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for BGP/BGP+ over ISIS Simulated Topology. [More Details](https://github.com/open-traffic-generator/models/pull/327)

  ```go
    loopback = simRtr.Ipv4Loopbacks().
                Add().
                SetName("IPv4Loopback").
                SetAddress(dutIPv4).
                SetEthName(simRtr.Ethernets().Items()[0].Name())
    simRtrBgp= simRtr.Bgp().
            SetRouterId(loopback.Address())
    simRtrBgpIntf = simRtrBgp.Ipv4Interfaces().Add().
            SetIpv4Name(loopback.Name())
    simRtrBgpIntf.Peers().Add().
            SetAsNumber(1111).
            SetAsType(gosnappi.BgpV4PeerAsType.EBGP).
            SetPeerAddress(fromPeerIp).
            SetName("BgpPeer1")
  ```

  Note: For configuration of simulated topology please refer [here](https://github.com/open-traffic-generator/ixia-c/releases/tag/v1.16.0-2).
* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for GRE header in traffic flows.

  ```go
    flow1 := config.Flows().Add()
    ...
    gre := flow1.Packet().Add().Gre()
    ...
  ```

  Note: By default the correct GRE Protocol value will be set automatically depending on next header eg. IPv4/v6.

### Bug Fix(s)

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where fetching ISIS learned information using `get_states` would sometimes fail with a error `<i>`Cannot clear data while transfer is in progress - data would be inconsistent`</i>`.
* <b><i>Ixia-C</i></b>: Issue is fixed where ARP/ND resolution was failing for LAG configurations with a mix of Loopback and connected interfaces.
* <b><i>Ixia-C</i></b>: Issue is fixed where on fetching BGP/BGP+ learned prefix information using `get_states` would return an incorrect prefix in certain scenarios. This was more likely to happen for IPv6 prefixes.
* <b><i>Ixia-C, UHD400</i></b>: Issue is fixed where if the DHCPv6 client type is configured as IANAPD, DHCPv6 Server `get_states` doesn't show IAPD addresses.
* <b><i>UHD400</i></b>: Issue is fixed where Auto MAC resolution was not working properly for multinic scenarios such as LAG, resulting in flows being transmitted with dest MAC as 00:00:00:00:00:00 and DUT not forwarding these packets.

#### Known Issues

* <b><i>Ixia-C, UHD400</i></b>: When DHCPv6 Server is configured with multiple pools, The DHCPv6 clients are not accepting addresses from different pools.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.16.0-2

> 18th November, 2024

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [1.16.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.16.0/artifacts/openapi.yaml) |
| snappi                     | [1.16.0](https://pypi.org/project/snappi/1.16.0)                                                                                              |
| gosnappi                   | [1.16.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.16.0)                                                        |
| keng-controller            | [1.16.0-2](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                         |
| ixia-c-traffic-engine      | [1.8.0.193](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                  |
| keng-app-usage-reporter    | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                                 |
| ixia-c-protocol-engine     | [1.00.0.415](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                                |
| keng-layer23-hw-server     | [1.16.0-2](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                  |
| keng-operator              | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                             |
| otg-gnmi-server            | [1.14.16](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                          |
| ixia-c-one                 | [1.16.0-2](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                             |
| UHD400                     | [1.5.1](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.5/1.5.1/artifacts.tar)                                    |

# Release Features(s)

* <b><i>Ixia-C, UHD400</i></b>: Support added for DHCPv6 Client and Server in control plane.

  - User will be the able to configure DHCPv6 Client and Server by the following code snippet.

  ```go
    // Configure a DHCP Client
      dhcpv6client := d1Eth1.Dhcpv6Interfaces().Add().
        SetName("p1d1dhcpv61")

      dhcpv6client.IaType().Iata()
      dhcpv6client.DuidType().Llt()

      // Configure a DHCPv6 Server
      d1Dhcpv6Server := d2.DhcpServer().Ipv6Interfaces().Add().
        SetName("p2d1Dhcpv6Server1").

      d1Dhcpv6ServerPool := d1Dhcpv6Server.SetIpv6Name("p2d1ipv6").
        Leases().Add().
        SetLeaseTime(3600)
      IaType := d1Dhcpv6ServerPool.IaType().Iata()
      IaType.
        SetStartAddress("2000:0:0:1::100").
        SetStep(1).
        SetSize(10).
        SetPrefixLen(64) 
  ```
* <b><i>UHD400</i></b>: Support of Egress Flow tracking for multiple flows is added any location of supported fields upto 10 bits.

  - Supported fields are `ethernet.src/dst`, `vlan.id`, `vlan.priority`, `ipv4.src/dst`, `ipv4.precedence`, `ipv6.src/dst`, `ipv6.traffic_class`.

  ```go
    eth := flow.EgressPacket().Add().Ethernet()
    ipv4 := flow.EgressPacket().Add().Ipv4()
    ipv4Tag := ipv4.Dst().MetricTags().Add()
    ipv4Tag.SetName("flow_ipv4_dst")
    ipv4Tag.SetOffset(22)
    ipv4Tag.SetLength(10)
  ```
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for ISIS Simulated Topology. [More Details](https://github.com/open-traffic-generator/models/pull/327)

  - Configuration for ISIS attributes for newly introduced simulated routers are identical to configuration for currently supported directly connected emulated routers.
  - `devices[i].ethernets[j].connection.simulated_link` is introduced to create a simulated ethernet connection to build a Simulated Topology.

  ```go
    simulatedRouterEthernet := simulatedRouter.Ethernets().Add().
                SetName("simRtrEth").
                SetMac("00:00:11:02:02:02")
    simulatedRouterEthernet.Connection().SimulatedLink().SetRemoteSimulatedLink("connRtrSimEth")

    connectedRouterSimulatedEthernet := connectedRouter.Ethernets().Add().
                SetName("connRtrSimEth").
                SetMac("00:00:01:01:01:01")
    connectedRouterSimulatedEthernet.Connection().SimulatedLink().SetRemoteSimulatedLink("simRtrEth")
  ```

  Note: `get_metrics/states` APIs are only applicable for the connected emulated routers and not for the simulated routers.
* <b><i>Ixia-C, UHD400, Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for fetching `lldp_neighbors[i].custom_tlvs[j].information` as hex bytes using `get_states` API. [More details](https://github.com/open-traffic-generator/models/pull/392)

### Bug Fix(s)

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where for certain scenarios such as retrieving large control capture buffer or fetching `get_metrics/states` for large amount of data results in errors similar to `<i>`"grpc: received message larger than max (7934807 vs. 4194304)"`</i>`.

  - For such scenarios note that the grpc receive buffer on the client should also be locally increased if necessary from default value of 4 MB.
* <b><i>Ixia-C</i></b>: Issue is fixed for LLDP where, when multiple custom tlvs are configured to be sent, sometimes the bytes in the `information` field in the outgoing LLDP PDUs were corrupted.

#### Known Issues

* <b><i>Ixia-C, UHD400</i></b>: When the DHCPv6 client type is configured as IANAPD, DHCPv6 Server `get_states` doesn't show IAPD addresses
* <b><i>Ixia-C, UHD400</i></b>: When DHCPv6 Server is configured with multiple pools, The DHCPv6 clients are not accepting addresses from different pools.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.14.0-1

> 25th October, 2024

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [1.14.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.14.0/artifacts/openapi.yaml) |
| snappi                     | [1.14.0](https://pypi.org/project/snappi/1.14.0)                                                                                              |
| gosnappi                   | [1.14.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.14.0)                                                        |
| keng-controller            | [1.14.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                         |
| ixia-c-traffic-engine      | [1.8.0.99](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                   |
| keng-app-usage-reporter    | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                                 |
| ixia-c-protocol-engine     | [1.00.0.405](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                                |
| keng-layer23-hw-server     | [1.14.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                  |
| keng-operator              | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                             |
| otg-gnmi-server            | [1.14.15](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                          |
| ixia-c-one                 | [1.14.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                             |
| UHD400                     | [1.4.0](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.4/1.4.0/artifacts.tar)                                    |

# Release Features(s)

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for OSPFv2. [details](https://github.com/open-traffic-generator/models/pull/384)

  ```go
    ospfRouter := device1.Ospfv2().
            SetName("OspfRtr").
            SetStoreLsa(true)

    intf := ospfRouter.Interfaces().Add().
                    SetName("OspfIntf").
                    SetIpv4Name("Ipv4Intf1")

    intf.Area().SetId(0)
    intf.NetworkType().PointToPoint()
    ospfRoutes := ospfRouter.V4Routes().
                            Add().
                            SetName("OspfRoutes")
    ospfRoutes.
            Addresses().
            Add().
            SetAddress("10.10.10.0").
            SetPrefix(24).
            SetCount(100).
            SetStep(2)
  ```

  - Learned LSAs can be fetched by the following

  ```go
    req := gosnappi.NewStatesRequest()
    req.Ospfv2Lsas().SetRouterNames(routerNames)
    res, err := client.GetStates(req)
  ```

  - OSPFv2 metrics can be fetched by the following

  ```go
    req := gosnappi.NewMetricsRequest()
    reqOspf := req.Ospfv2()
    reqOspf.SetRouterNames(routerNames)
  ```
* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added to update `flows[i].size` and `flows[i].rate` on the fly.

  ```go
    
    flow = get_config.Flows().Items()[0]
    flow.Rate().SetPps(120)
    flow.Size().SetFixed(512)

    flowUpdateCfg: = gosnappi.NewConfigUpdate().Flows()
    flowUpdateCfg.Flows().Append(flow)
    flowUpdateCfg.SetPropertyNames ([]gosnappi.FlowsUpdatePropertyNamesEnum{
      gosnappi.FlowsUpdatePropertyNames.SIZE, gosnappi.FlowsUpdatePropertyNames.RATE
    })

    configUpdate = gosnappi.NewConfigUpdate()
    configUpdate.SetFlows(flowUpdateCfg)
    res, err := client.Api().UpdateConfig(configUpdate)
  ```

### Bug Fix(s)

* <b><i>Ixia-C</i></b>: Issue where flows containing `ipv4/v6` header without `src/dst` specified was returning error on `set_config` `<i>`"Error flow [ flow-name ] has AUTO IPv4 src address and Tx device [ flow-end-point ] with no dhcpv4 interface"`</i>` is fixed.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values. If larger set of values are required for a field which are random, please use `random` instead of `values`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.13.0-9

> 4th October, 2024

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [1.13.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.13.0/artifacts/openapi.yaml) |
| snappi                     | [1.13.0](https://pypi.org/project/snappi/1.13.0)                                                                                              |
| gosnappi                   | [1.13.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.13.0)                                                        |
| keng-controller            | [1.13.0-9](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                         |
| ixia-c-traffic-engine      | [1.8.0.90](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                   |
| keng-app-usage-reporter    | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                                 |
| ixia-c-protocol-engine     | [1.00.0.404](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                                |
| keng-layer23-hw-server     | [1.13.0-5](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                  |
| keng-operator              | [0.3.34](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                             |
| otg-gnmi-server            | [1.14.14](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                          |
| ixia-c-one                 | [1.13.0-9](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                             |
| UHD400                     | [1.4.0](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.4/1.4.0/artifacts.tar)                                    |

# Release Features(s)

* <b><i>Keng-Operator</i></b>: go version is upgraded to use `v1.23` along with security updates.
* <b><i>Ixia-C</i></b>: Support added to send flows over DHCPv4 endpoints.

  ```go
    f1 := config.Flows().Add()
    f1.SetName(flowName).
      TxRx().Device().
      SetTxNames([]string{"p1d1dhcpv4_1"}).
      SetRxNames([]string{"p2d1ipv4"})
    f1Ip := f1.Packet().Add().Ipv4()
    // will be populated automatically with the the dynamically allocated Ip to DHCP client
    f1Ip.Src().Auto().Dhcp()
    …
    f2Ip.Dst().Auto().Dhcp()
  ```
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for LLDP.

  ```go
    // LLDP configuration.
    lldp := config.Lldp().Add()
    lldp.SystemName().SetValue(lldpSrc.systemName)
    lldp.SetName(lldpSrc.otgName)
    lldp.Connection().SetPortName(portName)
    lldp.ChassisId().MacAddressSubtype().
      SetValue(lldpSrc.macAddress)
  ```

### Bug Fix(s)

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: There was degradation in time taken for starting large number of  BGP/BGP+ peers on one port. This issue is fixed.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: There was an exception being returned from `set_config` on creating multiple loopbacks in a device and configuring protocols on top of that. This issue is fixed.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If multiple routes are received by a BGP/BGP+ peer with some having MED/Local Preference and some not having MED/Local Preference, in `get_states` MED/Local Preference were not being correctly returned. This issue is fixed.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.13.0-1

> 17th September, 2024

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [1.13.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.13.0/artifacts/openapi.yaml) |
| snappi                     | [1.13.0](https://pypi.org/project/snappi/1.13.0)                                                                                              |
| gosnappi                   | [1.13.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.13.0)                                                        |
| keng-controller            | [1.13.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                         |
| ixia-c-traffic-engine      | [1.8.0.25](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                   |
| keng-app-usage-reporter    | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                                 |
| ixia-c-protocol-engine     | [1.00.0.399](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                                |
| keng-layer23-hw-server     | [1.13.0-3](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                  |
| keng-operator              | [0.3.30](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                             |
| otg-gnmi-server            | [1.14.14](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                          |
| ixia-c-one                 | [1.13.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                             |
| UHD400                     | [1.4.0](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.4/1.4.0/artifacts.tar)                                    |

# Release Features(s)

* <b><i>gosnappi</i></b>: `gosnappi` is updated to work with `go` >= `v1.21`.

  - Older versions of `go` are no longer supported.
    - When older version of `go` is installed on the server, User will be liable to get errors like `"slices: package slices is not in GOROOT (/root/.local/go/src/slices)"`.

  Note: `keng-controller` and `otg-gnmi-server` are upgraded to use `go` `v1.23`.
* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne), UHD400</i></b>: Support added for BGP GracefulRestart Notification Enhancement based on [RFC8538](https://datatracker.ietf.org/doc/html/rfc8538).

  - To enable advertisement of Notification support in GracefulRestart capability:

  ```go
      peer.GracefulRestart().SetEnableNotification(true)
  ```

  - To optionally send Notification when peer is going down during `InitiateGracefulRestart` trigger:

  ```go
      grAction := gosnappi.NewControlAction()
      bgpPeersRestart := grAction.Protocol().Bgp().InitiateGracefulRestart()
      bgpPeersRestart.
          SetPeerNames([]string{"peer1"}).
          SetRestartDelay(20)
      notification:= bgpPeersRestart.Notification()
      if sendHardReset == true {            
        notification.Cease().SetSubcode(
          gosnappi.DeviceBgpCeaseErrorSubcode.HARD_RESET_CODE6_SUBCODE9)
      } 
      else {
        /* Send anything else except hard reset */ 
        notification.Cease().SetSubcode(
            gosnappi.DeviceBgpCeaseErrorSubcode.OUT_OF_RESOURCES_CODE6_SUBCODE8)
      }
  ```
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added to update traffic rate on the fly.

  ```go
    req := gosnappi.NewConfigUpdate()
    reqFlow := req.Flows().SetPropertyNames([]gosnappi.FlowsUpdatePropertyNamesEnum{
      gosnappi.FlowsUpdatePropertyNames.RATE,
    })
    f1.Rate().SetPps(100) // f1 is an existing flow in the config
    reqFlow.Flows().Append(f1)
      gosnappi.NewApi().UpdateConfig(req)
  ```

### Bug Fix(s)

* <b><i>UHD400</i></b>: Issue where `flows[i].packet.ipv6.dst.increment` was not being reflected in transmitted packets when two or more flows were configured, is now fixed.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.12.0-1

> 2nd September, 2024

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [1.12.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.12.0/artifacts/openapi.yaml) |
| snappi                     | [1.12.0](https://pypi.org/project/snappi/1.12.0)                                                                                              |
| gosnappi                   | [1.12.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.12.0)                                                        |
| keng-controller            | [1.12.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                         |
| ixia-c-traffic-engine      | [1.8.0.25](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                   |
| keng-app-usage-reporter    | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                                 |
| ixia-c-protocol-engine     | [1.00.0.398](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                                |
| keng-layer23-hw-server     | [1.12.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                  |
| keng-operator              | [0.3.30](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                             |
| otg-gnmi-server            | [1.14.12](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                          |
| ixia-c-one                 | [1.12.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                             |
| UHD400                     | [1.3.5](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.3/1.3.5/artifacts.tar)                                    |

# Release Features(s)

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for DHCPv6 client interfaces to be used as source/destination for device traffic.

  - In this the learned IPv6 address from the DHCPv6 server is automatically populated in `ipv6.src/dst` if the choice is set to auto.dhcp.

  ```go
    clientToServerFlow.SetName("ClientToServer").TxRx().Device().
    SetTxNames([]string{"DHCPv6ClientName"}).
    SetRxNames([]string{"DHCPv6ServerInterfaceName"})
    clientToServerFlow.Packet().Add().Ethernet()
    clientToServerFlowIp := clientToServerFlow.Packet().Add().Ipv6()
    clientToServerFlowIp.Src().Auto().Dhcp()

    serverToClientFlow.SetName("ServerToClient").TxRx().Device().
        SetTxNames([]string{"DHCPv6ServerInterfaceName"}).
        SetRxNames([]string{"DHCPv6ClientName"})
    serverToClientFlow.Packet().Add().Ethernet()
    serverToClientFlowIp := serverToClientFlow.Packet().Add().Ipv6()
    serverToClientFlowIp.Dst().Auto().Dhcp()
  ```

  Note: For DHCPv6 client to DHCPv6 server each flow supports only one source endpoint in tx_rx.device.tx_names, hence a separate flow has to be configured for each DHCPv6 client if packet[i].ipv6.src.auto.dhcp is set.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for `devices[i].ethernets[j].dhcpv6_interfaces[k].options/options_request` and `devices[i].dhcp_server.ipv6_interfaces[j].options`.

  ```go
        // Configure a DHCPv6 Client
        dhcpv6Client := d1Eth1.Dhcpv6Interfaces().Add().
          SetName("DHCPv6-Client")

        .........

        //options
        dhcpv6Client.Options().VendorInfo().
          SetEnterpriseNumber(1000).
          OptionData().
          Add().
          SetCode(88).
          SetData("enterprise")
        dhcpv6Client.Options().VendorInfo().AssociatedDhcpMessages().All()

        //option request
        dhcpv6Client.OptionsRequest().Request().Add().BootfileUrl()
        dhcpv6Client.OptionsRequest().Request().Add().Custom().SetType(3)
        dhcpv6Client.OptionsRequest().AssociatedDhcpMessages().All()

        // Configure a DHCPv6 Server
        dhcpv6Server := d2.DhcpServer().Ipv6Interfaces().Add().
          SetName("DHCPv6-Server")

        ............
        dhcpv6Server.Options().BootfileUrl().SetUrl("URL").AssociatedDhcpMessages().All()
          dhcpv6Server.Options().Dns().SetPrimary("8::8").SecondaryDns().Add().SetIp("9::9")
  ```
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for `devices[i].dhcp_server.ipv6_interfaces[j].leases[k].ia_type.choice.iapd/ianapd`.

  ```go
        // Configure a DHCPv6 Server
        dhcpv6Server := d2.DhcpServer().Ipv6Interfaces().Add().
          SetName("DHCPv6-Server")

        dhcpv6ServerPool := dhcpv6Server.SetIpv6Name("p2d1ipv6").
          Leases().Add().
          SetLeaseTime(3600)
        IaType := dhcpv6ServerPool.IaType().Iapd()
        IaType.
          SetAdvertisedPrefixLen(64).
          SetStartPrefixAddress("2000:0:0:100::0").
          SetPrefixStep(1).
          SetPrefixSize(10)
  ```
* <b><i>Ixia-c</i></b>: Support added for sending Organizational tlvs in LLDP PDUs.

  ```go
    lldp := config.Lldp().Items()[0]

    orgInfos1 := lldp.OrgInfos().Add()
    orgInfos1.Information().SetInfo("AABB11")
    orgInfos1.SetOui("1abcdf").SetSubtype(1)
  ```

  Note: Received Organizational tlvs can be seen in the `get_states` response of `lldp_neighbors`.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.8.0-1

> 20th August, 2024

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [1.8.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.8.0/artifacts/openapi.yaml) |
| snappi                     | [1.8.0](https://pypi.org/project/snappi/1.8.0)                                                                                              |
| gosnappi                   | [1.8.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.8.0)                                                        |
| keng-controller            | [1.8.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                        |
| ixia-c-traffic-engine      | [1.8.0.25](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                 |
| keng-app-usage-reporter    | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.393](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                              |
| keng-layer23-hw-server     | [1.8.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                 |
| keng-operator              | [0.3.30](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                           |
| otg-gnmi-server            | [1.14.8](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                         |
| ixia-c-one                 | [1.8.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                            |
| UHD400                     | [1.3.5](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.3/1.3.5/artifacts.tar)                                  |

# Release Features(s)

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for DHCPv6 Client and Server in control plane. [details](https://github.com/open-traffic-generator/models/pull/369)

  - User will be the able to configure DHCPv6 Client and Server by the following code snippet.

  ```go
        // Configure a DHCP Client
        dhcpv6client := d1Eth1.Dhcpv6Interfaces().Add().
          SetName("p1d1dhcpv61")

        dhcpv6client.IaType().Iata()
        dhcpv6client.DuidType().Llt()

        // Configure a DHCPv6 Server
        d1Dhcpv6Server := d2.DhcpServer().Ipv6Interfaces().Add().
          SetName("p2d1Dhcpv6Server1").

        d1Dhcpv6ServerPool := d1Dhcpv6Server.SetIpv6Name("p2d1ipv6").
          Leases().Add().
          SetLeaseTime(3600)
        IaType := d1Dhcpv6ServerPool.IaType().Iata()
        IaType.
          SetStartAddress("2000:0:0:1::100").
          SetStep(1).
          SetSize(10).
          SetPrefixLen(64) 
  ```

  Note: Support for `devices[i].dhcp_server.ipv6_interfaces[j].options` and `devices[i].dhcp_server.ipv6_interfaces[j].leases[k].ia_type.choice.iapd/ianapd` will be available in the subsequent sprints.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: gNMI support added to fetch control plane metics and states of DHCPv6 [Client](https://github.com/open-traffic-generator/models-yang/blob/main/artifacts/open-traffic-generator-dhcpv6client.txt) and [Server](https://github.com/open-traffic-generator/models-yang/blob/main/artifacts/open-traffic-generator-dhcpv6server.txt).

  - Support added for DHCPv6 Client/Server metrics using following gNMI paths.

  ```gNMI
   // dhcpv6 client
   dhcpv6-clients/dhcpv6-client[name=*]/state/counters

   // dhcpv6 server
   dhcpv6-servers/dhcpv6-server[name=*]/state/counters
  ```

  - Support added for DHCPv6 Client/Server states using following gNMI paths.

  ```gNMI
   // dhcpv6 client
   dhcpv6-clients/dhcpv6-client[name=*]/state/interface

   // dhcpv6 server
   dhcpv6-servers/dhcpv6-server[name=*]/state/interface
  ```

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4/v6 clients receive the leased IPv4/v6 addresses from the DHCPv4/v6 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.7.2-1

> 7th August, 2024

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [1.7.1](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.7.1/artifacts/openapi.yaml) |
| snappi                     | [1.7.2](https://pypi.org/project/snappi/1.7.2)                                                                                              |
| gosnappi                   | [1.7.2](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.7.2)                                                        |
| keng-controller            | [1.7.2-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                        |
| ixia-c-traffic-engine      | [1.8.0.25](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                 |
| keng-app-usage-reporter    | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.392](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                              |
| keng-layer23-hw-server     | [1.7.1-4](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                 |
| keng-operator              | [0.3.30](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                           |
| otg-gnmi-server            | [1.14.7](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                         |
| ixia-c-one                 | [1.7.2-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                            |
| UHD400                     | [1.3.5](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.3/1.3.5/artifacts.tar)                                  |

# Release Features(s)

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for new traffic applying infrastructure.

  - Instead of <b><i>"Failed to apply flow configurations due to: Please contact Ixia Support."</i></b> ,
    - In scenarios where underlying hardware module doesn't have the resources to apply the flow a proper error message such as <b><i>"Failed to apply flow configurations due to: Error  occurred for flow 'ipv6flowlabel': The Tx Ports of the flow do not support the combinations of fields and size of value lists configured. Please reduce the size of the value lists or/and fields with value lists configured or use a load module ( or variant) with more resources."</i></b> Based on this either test can be modified or appropriate load modules can be used for the test.
    - There were certain scenarios with large `values` in packet fields in the flows which were failing with above error inspite of being within the modules capabilities and can now be applied without any error.
  - Earlier configuration with multiples flows with large `values` in packet fields would fail with error as <b><i>"Failed to apply flow configurations due to: Traffic configuration exceeds port background memory size."</i></b>. This issue is also fixed with the upgrade to new traffic applying infrastructure.
  - Issue where  correct `values`/`increment`/`decrement` for `ethernet.src/dst` was not being transmitted on the wire is fixed.
  - In this new infrastructure, traffic will be directly applied to the hardware ports resulting in better performance on `set_transmit_state`.
* <b><i>gosnappi</i></b>: Client side file organization of the `gosnappi` sdk is modified to allow for better auto-completion support when writing test programs.
  Note: Client must be upgraded to gosnappi [v1.7.2](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.7.2).
* <b><i>Ixia-C, UHD400</i></b>: Support added for DHCPv4 Client and Server in control plane. [details](https://github.com/open-traffic-generator/models/pull/371)

  - User will be the able to configure DHCPv4 Client and Server by the following code snippet. More comprehensive [B2B example](https://github.com/open-traffic-generator/featureprofiles/blob/dev-dhcp/feature/dhcp/dhcpv4_client_server_b2b_test.go)

  ```go
    // Configure a DHCP Client
    dhcpclient := d1Eth1.Dhcpv4Interfaces().Add().
        SetName("p1d1dhcpv41")

    dhcpclient.FirstServer()
    dhcpclient.ParametersRequestList().
        SetSubnetMask(true).
        SetRouter(true).
        SetRenewalTimer(true)

  // Configure a DHCP Server
    d2Dhcpv4Server := d2.DhcpServer().Ipv4Interfaces().Add().
        SetName("p2d1dhcpv4server")

    d2Dhcpv4Server.SetIpv4Name("p2d1ipv4").AddressPools().
        Add().SetName("pool1").
        SetLeaseTime(3600).
        SetStartAddress("100.1.100.1").
        SetStep(1).
        SetCount(1).
        SetPrefixLength(16).Options().SetRouterAddress("100.1.0.1").SetEchoRelayWithTlv82(true)
  ```
* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne), UHD400</i></b>: Support added for `random` in following flow fields. [details](https://github.com/open-traffic-generator/models/pull/380)

  - `ipv4.src/dst`
  - `ipv6.flow_label`
  - `tcp.src_port/dst_port`
  - `udp.src_port/dst_port`

    - User can configure by using following snippet.
      ```go
        ipv6 := flow1.Packet().Add().Ipv6()
        ipv6.FlowLabel().Random().SetMin(1).SetMax(1048574).SetCount(250000).SetSeed(1)
      ```

    Note: For <b><i>UHD400</i></b> an intermittent issue is present on using `random`, where `rx` fields of `flow_metrics` can return zero values.
* <b><i>Ixia-C</i></b>: New environment variable `OPT_ADAPTIVE_CPU_USAGE=""` is introduced for docker based ixia-c-traffic-engine setups which enables adaptive CPU usage on the `rx` port for a flow. By default a non adaptive receiver is used when the `rx` CPU core usage reaches up to 100%. The adaptive receiver reduces `rx` CPU core usage from 100% to less than 5% in idle mode. To disable the adaptive receiver please remove this environment variable from docker run command. It is recommended to also pin the `rx` to specific cpu cores using the `ARG_CORE_LIST` environment variable when enabling `OPT_ADAPTIVE_CPU_USAGE`.

  - Example docker usage:

  ```yml
    docker run --net=host --privileged --rm -d \
      -e OPT_LISTEN_PORT="5555" \
      -e ARG_CORE_LIST="1 2 3" \
      -e ARG_IFACE_LIST="virtual@af_packet,enp7s0" \
      -e OPT_NO_HUGEPAGES="Yes" \
      -e OPT_ADAPTIVE_CPU_USAGE="" \
      --name ixia-c-traffic-engine \
      ixia-c-traffic-engine:1.8.0.25
  ```

### Bug Fix(s)

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue where `flow_metrics` were not being returned within timeout resulting in <b><i>"Could not send message, error: unexpected queue Get(1) error: queue: disposed" and "Stats may be inconsistent"</i></b> error is fixed.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue where BGP/BGP+ learned information containing `origin` of type `incomplete` was not being returned properly by `get_states` is fixed. This would result in deserialization error while accessing BGP/BGP+ learned information using `otg-gNMI-server`.
* <b><i>Ixia Chassis & Appliances(AresOne)</i></b>: Issue where `port_metrics` were not available when load module of type `1 x 400G AresOne-M` with transceiver of type `800GE LAN QSFP-DD` was being used, is fixed.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue where `set_control_state.protocol.route.state=withdraw/advertise` is triggered with an empty `names` field, all configured route ranges were being not withdrawn or advertised, is fixed.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue where on `set_control_state.protocol.all.state=start`, a `l1` `up/down` event was triggered even when `l1` state was already `up`, is now fixed.

  Note: If port is in `down` state, it has to be brought back to `up` state before starting a test.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4 clients receive the leased IPv4 addresses from the DHCPv4 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.6.2-13

> 19th July, 2024

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [1.6.2](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.6.2/artifacts/openapi.yaml) |
| snappi                     | [1.6.2](https://pypi.org/project/snappi/1.6.2)                                                                                              |
| gosnappi                   | [1.6.2](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.6.2)                                                        |
| keng-controller            | [1.6.2-13](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                       |
| ixia-c-traffic-engine      | [1.8.0.12](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                 |
| keng-app-usage-reporter    | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.390](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                              |
| keng-layer23-hw-server     | [1.6.2-4](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                 |
| keng-operator              | [0.3.30](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                           |
| otg-gnmi-server            | [1.14.6](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                         |
| ixia-c-one                 | [1.6.2-13](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                           |
| UHD400                     | [1.3.3](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.3/1.3.3/artifacts.tar)                                  |

# Release Features(s)

* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne)</i></b>: gNMI support added for `first-timestamp` and `last-timestamp` in flow metrics. [details](https://github.com/open-traffic-generator/models-yang/blob/main/artifacts/open-traffic-generator-flow.txt)

  - User needs to set `flows[i].metrics.timestamps=true` to fetch these new fields.

  ```gNMI
    module: open-traffic-generator-flow
    +--rw flows
      +--ro flow* [name]
        +--ro name              -> ../state/name
        +--ro state
          |  +--ro name?              string
          .........
          |  +--ro first-timestamp?   decimal64
          |  +--ro last-timestamp?    decimal64
  ```

### Bug Fix(s)

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue where `devices[i].rsvp.ipv4_interfaces[j].summary_refresh_interval` was not setting correctly, is fixed.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue where destination mac address was not getting resolved properly for traffic over ISIS IPv6 routes, is fixed.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4 clients receive the leased IPv4 addresses from the DHCPv4 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.6.2-1

> 28th June, 2024

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [1.6.2](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.6.2/artifacts/openapi.yaml) |
| snappi                     | [1.6.2](https://pypi.org/project/snappi/1.6.2)                                                                                              |
| gosnappi                   | [1.6.2](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.6.2)                                                        |
| keng-controller            | [1.6.2-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                        |
| ixia-c-traffic-engine      | [1.8.0.12](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                 |
| keng-app-usage-reporter    | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.390](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                              |
| keng-layer23-hw-server     | [1.6.2-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                 |
| keng-operator              | [0.3.30](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                           |
| otg-gnmi-server            | [1.14.4](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                         |
| ixia-c-one                 | [1.6.2-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                            |
| UHD400                     | [1.3.3](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.3/1.3.3/artifacts.tar)                                  |

# Release Features(s)

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for DHCPv4 client interfaces to be used as source/destination for device traffic.

  - In this the learned IPv4 address from the DHCPv4 server is automatically populated in `ipv4.src/dst` if the choice is set to `auto.dhcp`.

  ```go
    clientToServerFlow.SetName("ClientToServer").TxRx().Device().
    SetTxNames([]string{"DHCPv4ClientName"}).
    SetRxNames([]string{"DHCPv4ServerInterfaceName"})
    clientToServerFlowIp := clientToServerFlow.Packet().Add().Ipv4()
    clientToServerFlowIp.Src().Auto().Dhcp()

    serverToClientFlow.SetName("ServerToClient").TxRx().Device().
        SetTxNames([]string{"DHCPv4ServerInterfaceName"}).
        SetRxNames([]string{"DHCPv4ClientName"})
    serverToClientFlowIp := serverToClientFlow.Packet().Add().Ipv4()
    serverToClientFlowIp.Dst().Auto().Dhcp()
  ```

  Note: For DHCPv4 client to DHCPv4 server each flow supports only one source endpoint in `tx_rx.device.tx_names`, hence a separate flow has to be configured for each DHCPv4 client if `packet[i].ipv4.src.auto.dhcp` is set.
* <b><i>Ixia-C</i></b>: Support added for multiple address groups in BGPv4/v6 routes.

  ```go
    route = peer.V4Routes().Add().
      SetNextHopIpv4Address("2.2.2.2").
      SetName("peer1.rr1")

    route.Addresses().Add().
      SetAddress("20.20.20.1").SetPrefix(32).SetCount(2).SetStep(2)

    route.Addresses().Add().
      SetAddress("20.20.21.1").SetPrefix(32).SetCount(2).SetStep(2)
  ```

### Bug Fix(s)

* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue where if a BGPv4/v6 prefix with extended-community or community attributes was updated via a BGP Update with the extended-community or community attribute deleted without a Route Withdraw in between , the subsequent get_states call on the bgp prefixes would incorrectly continue to show the extended-community or community attributes learned via the previous received Update is fixed.
* <b><i>Ixia-C</i></b>: Issue where If a test was setup such that only test port would initiate ARP/ND and time taken to configure the soft-DUT connected to the test port was taking extended time such that it would not respond to ARP/ND requests within 10s, ARP/ND procedures would fail resulting in test failures in ARP/ND verification step is fixed.
* <b><i>Ixia-C</i></b>: Issue where if a IPv6 address on the emulated interface was configured in non-shortest format e.g.  `2001:0db8::192:0:2:2` instead of `2001:db8::192:0:2:2` (notice the redundant leading 0 in :0db8), the test port would not initiate IPv6 Neighbor Discovery for corresponding IPv6 gateway result in Neighbor Discovery failure is fixed.
* <b><i>Keng-Operator</i></b>: Some fixes are provided to handle security warnings raised by k8s security scanning tool such as `<i>'container "manager" in Deployment "ixiatg-op-controller-manager" does not set readOnlyRootFilesystem: true in its securityContext. This setting is encouraged because it can prevent attackers from writing malicious binaries into runnable locations in the container filesystem.'``</i>`.
* <b><i>UHD400</i></b>: Issue is fixed where `frames_rx` is reported twice of `frames_tx` in `flow_metrics` is fixed.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4 clients receive the leased IPv4 addresses from the DHCPv4 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.5.1-12

> 14th June, 2024

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [1.5.1](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.5.1/artifacts/openapi.yaml) |
| snappi                     | [1.5.1](https://pypi.org/project/snappi/1.5.1)                                                                                              |
| gosnappi                   | [1.5.1](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.5.1)                                                        |
| keng-controller            | [1.5.1-12](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                       |
| ixia-c-traffic-engine      | [1.8.0.12](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                 |
| keng-app-usage-reporter    | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.383](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                              |
| keng-layer23-hw-server     | [1.5.1-6](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                 |
| keng-operator              | [0.3.29](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                           |
| otg-gnmi-server            | [1.14.2](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                         |
| ixia-c-one                 | [1.5.1-12](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                           |
| UHD400                     | [1.2.9](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.2/1.2.9/artifacts.tar)                                  |

# Release Features(s)

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: gNMI support for `GetStates` of DHCP Server added.

  - [DHCPv4 Server](https://github.com/open-traffic-generator/models-yang/blob/main/artifacts/open-traffic-generator-dhcpv4server.txt)

  ```gNMI
    # States information
    dhcpv4-servers/dhcpv4-servers[name=serverName]/state/leases
  ```
* <b><i>UHD400</i></b>: Value-list support added for IPv4 `dscp` field.

  ```go
    flowEth := flow.Packet().Add().Ethernet()
    .... 
    ipv4 := flow.Packet().Add().ipv4()
      ipv4.Src().SetValue(srcAddr)
      ipv4.Dst().SetValue(dstAddr)
      ipv4.Priority().Dscp().Phb().SetValues([]uint32{10,12,14,18 ...})
  ```

### Bug Fix(s)

* <b><i>Ixia-C</i></b>: Issue where withdrawing BGP/BGP+ routes using `set_control_state.protocol.route.withdraw` was failing in multi-nic topology is fixed.
* <b><i>Ixia Chassis & Appliances(AresOne)</i></b>: Issue where after running BGP/BGP+ tests on multi-nic ports would result intermittently in `context deadline` errors for subsequent tests/sub tests is fixed.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue where after running tests involving continuous connect/reconnect of test ports for long duration (e.g. 2 - 3 hrs) would result in intermittent `context deadline` errors for a bunch of consecutive tests is fixed.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `StartProtocols`/`set_control_state.protocol.all.start` can get stuck till the time all DHPCv4 clients receive the leased IPv4 addresses from the DHCPv4 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.5.1-3

> 1st June, 2024

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [1.5.1](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.5.1/artifacts/openapi.yaml) |
| snappi                     | [1.5.1](https://pypi.org/project/snappi/1.5.1)                                                                                              |
| gosnappi                   | [1.5.1](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.5.1)                                                        |
| keng-controller            | [1.5.1-3](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                        |
| ixia-c-traffic-engine      | [1.8.0.12](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                 |
| keng-app-usage-reporter    | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.383](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                              |
| keng-layer23-hw-server     | [1.5.1-4](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                 |
| keng-operator              | [0.3.29](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                           |
| otg-gnmi-server            | [1.14.2](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                         |
| ixia-c-one                 | [1.5.1-3](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                            |
| UHD400                     | [1.2.8](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.2/1.2.8/artifacts.tar)                                  |

# Release Features(s)

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for DHCPv4 Client and Server in control plane. [details](https://github.com/open-traffic-generator/models/pull/371)

  - User will be the able to configure DHCPv4 Client and Server by the following code snippet. More comprehensive [B2B example](https://github.com/open-traffic-generator/featureprofiles/blob/dev-dhcp/feature/dhcp/dhcpv4_client_server_b2b_test.go)

  ```go
    // Configure a DHCP Client
      dhcpclient := d1Eth1.Dhcpv4Interfaces().Add().
          SetName("p1d1dhcpv41")

      dhcpclient.FirstServer()
      dhcpclient.ParametersRequestList().
          SetSubnetMask(true).
          SetRouter(true).
          SetRenewalTimer(true)

    // Configure a DHCP Server
      d2Dhcpv4Server := d2.DhcpServer().Ipv4Interfaces().Add().
          SetName("p2d1dhcpv4server")

      d2Dhcpv4Server.SetIpv4Name("p2d1ipv4").AddressPools().
          Add().SetName("pool1").
          SetLeaseTime(3600).
          SetStartAddress("100.1.100.1").
          SetStep(1).
          SetCount(1).
          SetPrefixLength(16).Options().SetRouterAddress("100.1.0.1").SetEchoRelayWithTlv82(true)
  ```
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: gNMI support added to fetch DHCPv4 Client and Server statistics.

  - [DHCPv4 Client](https://github.com/open-traffic-generator/models-yang/blob/main/artifacts/open-traffic-generator-dhcpv4client.txt)

  ```gNMI
    # Combined metrics and states information
    dhcpv4-clients/dhcpv4-client[name=clientName]/state

    # Metrics information 
    dhcpv4-clients/dhcpv4-client[name=clientName]/state/counters

    # States information
    dhcpv4-clients/dhcpv4-client[name=clientName]/state/interface
  ```

  - [DHCPv4 Server](https://github.com/open-traffic-generator/models-yang/blob/main/artifacts/open-traffic-generator-dhcpv4server.txt)

  ```gNMI
    # Combined metrics and states information
    dhcpv4-servers/dhcpv4-servers[name=serverName]/state

    # Metrics information
    dhcpv4-servers/dhcpv4-servers[name=serverName]/state/counters

    # States information
    dhcpv4-servers/dhcpv4-servers[name=serverName]/state/leases (For now it will return empty responses.)
  ```

  Note: Support for `GetStates`/`dhcpv4-servers/dhcpv4-servers[name=serverName]/state/leases` of DHCP Server will be provided in subsequent release.

### Bug Fix(s)

* <b><i>UHD400</i></b>: An issue has been fixed where, Despite proper ARP resolution, packets of `flows` of type `device` might not get forwarded by the DUT, resulting in 0 `rx` statistics.
  This issue is visible for UHD400/ixia-c releases up to `v1.5.0-1`.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: `set_control_state.protocol.all.start` can get stuck till the time all DHPCv4 clients receive the leased IPv4 addresses from the DHCPv4 server/relay agent. This may result in getting `"context deadline exceeded"` error in the test program.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.5.0-1

> 23rd May, 2024

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [1.5.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.5.0/artifacts/openapi.yaml) |
| snappi                     | [1.5.0](https://pypi.org/project/snappi/1.5.0)                                                                                              |
| gosnappi                   | [1.5.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.5.0)                                                        |
| keng-controller            | [1.5.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                        |
| ixia-c-traffic-engine      | [1.8.0.7](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                  |
| keng-app-usage-reporter    | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.382](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                              |
| keng-layer23-hw-server     | [1.5.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                 |
| keng-operator              | [0.3.28](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                           |
| otg-gnmi-server            | [1.14.1](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                         |
| ixia-c-one                 | [1.5.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                            |
| UHD400                     | [1.2.7](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.2/1.2.7/artifacts.tar)                                  |

# Bug Fix(s)

* <b><i>Ixia-C</i></b>: An issue has been detected whereby some internal certificates used in the ixia-c containerized solution has expired. <b><i>This is fixed in this patch build.</i></b>

  The most common manifestation of this is that despite proper ARP resolution, Traffic Start in tests will fail in combined protocol-engine/traffic-engine setups with `Error occurred while starting flows: [error starting tx port <portname>: unsuccessful Response: MAC address resolution failed for IP: <ip address>  ]`.

  <b><i>This issue should not affect standalone traffic-engine setups using 'port' or raw traffic flows.</i></b>

  This issue is visible for ixia-c community releases starting from `v0.1.0-3` to `v1.4.0-15`.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.4.0-15

> 20th May, 2024

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [1.4.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.4.0/artifacts/openapi.yaml) |
| snappi                     | [1.4.0](https://pypi.org/project/snappi/1.4.0)                                                                                              |
| gosnappi                   | [1.4.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.4.0)                                                        |
| keng-controller            | [1.4.0-15](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                       |
| ixia-c-traffic-engine      | [1.8.0.3](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                  |
| keng-app-usage-reporter    | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.379](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                              |
| keng-layer23-hw-server     | [1.4.0-3](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                 |
| keng-operator              | [0.3.28](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                           |
| otg-gnmi-server            | [1.13.18](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                        |
| ixia-c-one                 | [1.4.0-15](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                           |
| UHD400                     | [1.2.7](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.2/1.2.7/artifacts.tar)                                  |

# Bug Fix(s)

* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne), UHD400</i></b>: Issue is fixed where metric columns were being returned that were not part of the requested metric columns in the `get_metrics` request for `port`/`flow`.
* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne), UHD400</i></b> Issue where BGP learned information intermittently fails to correctly fetch information from peers across multiple test ports is fixed.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue where `flow_metrics[i].timestamps.first_timestamp_ns/last_timestamp_ns` is being returned with wrong values is fixed.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>UHD400</i></b>: Packets will not be transmitted if `flows[i].rate.pps` is less than 50.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.4.0-1

> 7th May, 2024

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [1.4.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.4.0/artifacts/openapi.yaml) |
| snappi                     | [1.4.0](https://pypi.org/project/snappi/1.4.0)                                                                                              |
| gosnappi                   | [1.4.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.4.0)                                                        |
| keng-controller            | [1.4.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                        |
| ixia-c-traffic-engine      | [1.6.0.167](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                |
| keng-app-usage-reporter    | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.379](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                              |
| keng-layer23-hw-server     | [1.4.0-2](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                 |
| keng-operator              | [0.3.28](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                           |
| otg-gnmi-server            | [1.13.18](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                        |
| ixia-c-one                 | [1.4.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                            |
| UHD400                     | [1.2.7](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.2/1.2.7/artifacts.tar)                                  |

# Release Features(s)

* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne), UHD400</i></b>: Support added for fetching information about received extended community attributes in `get_states` for `bgp_prefixes`.

  - OTG support [details](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/master/artifacts/openapi.yaml&nocors#tag/Monitor/operation/get_states). For more details and example please refer [here](https://github.com/open-traffic-generator/models/pull/374).

    ```
    monitor/get_state/responses/200/bgp_prefixes/ipv[4|6]_unicast_prefixes/extended_communities
    ```
  - gNMI support [details](https://github.com/open-traffic-generator/models-yang/blob/main/artifacts/open-traffic-generator-bgp.txt).

    ```
      bgp-peers/bgp-peer[name=*]/unicast-ipv4-prefixes/unicast-ipv4-prefix/state/extended-community

      bgp-peers/bgp-peer[name=*]/unicast-ipv6-prefixes/unicast-ipv6-prefix/state/extended-community
    ```

  Note: To store the received routes, please set `devices[i].bgp.ipv4/v6_interfaces[j].peers[k].learned_information_filter.unicast_ipv4/v6_prefix=true`.
* <b><i>OTG-gNMI-Server</i></b>: Support added for get software and sdk version of keng-controller. [details](https://github.com/open-traffic-generator/models-yang/blob/main/artifacts/open-traffic-generator-platform.txt)

  * gNMI query path
    ```
    /components/component[name=keng-controller]/
    ```

# Bug Fix(s)

* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne), UHD400</i></b>: Issue is fixed where metric columns were being returned that were not part of the requested metric columns in the `get_metrics` request for `bgpv4`/`bgpv6`/`isis`/`rsvp`/`lag`/`lacp`.
* <b><i>Ixia-C</i></b>: Issue is fixed where extended communities of type Transitive IPv4 were being sent with reversed bytes on the wire is fixed.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue where storage of learned LSPs for ISIS was always enabled is now fixed. User can enable it by setting `devices[i].isis.basic.learned_lsp_filter=true`.
* <b><i>UHD400</i></b>: Issue where tx and rx statistics returned erroneously for multiple runs on same traffic config is now fixed.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.3.0-2

> 19th April, 2024

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [1.3.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.3.0/artifacts/openapi.yaml) |
| snappi                     | [1.3.0](https://pypi.org/project/snappi/1.3.0)                                                                                              |
| gosnappi                   | [1.3.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.3.0)                                                        |
| keng-controller            | [1.3.0-2](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                        |
| ixia-c-traffic-engine      | [1.6.0.167](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                |
| keng-app-usage-reporter    | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.378](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                              |
| keng-layer23-hw-server     | [1.3.0-4](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                 |
| keng-operator              | [0.3.28](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                           |
| otg-gnmi-server            | [1.13.15](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                        |
| ixia-c-one                 | [1.3.0-2](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                            |
| UHD400                     | [1.2.4](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.2/1.2.4/artifacts.tar)                                  |

# Release Features(s)

* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne), UHD400</i></b>: Support added for advertising Segment Routing Traffic Engineering(SR-TE) policy using `replay_updates`.
  ```go
    peer.Capability().SetIpv4SrTePolicy(true) 
    updateReplayBlock := peer.ReplayUpdates().StructuredPdus()
    adv := updateReplayBlock.Updates().Add()
    ...
    adv.PathAttributes().
      Community().
      Add().
      NoAdvertised()
    ipv4_sr_routes_adv := adv.PathAttributes().
      MpReach().
      Ipv4Srpolicy()
    ipv4_sr_routes_adv.SetEndpoint("0.0.0.0").
      SetColor(100).
      SetDistinguisher(1)
    sr := adv.PathAttributes().
      TunnelEncapsulation().
      SrPolicy()
    sr.Preference().SetValue(3)
    sr.PolicyName().SetValue("TypeA Policy")
    ...
    sr.BindingSegmentIdentifier().Mpls().
      SetFlagSpecifiedBsidOnly(true).
      MplsSid().
      SetLabel(22222)
    segmentList := sr.SegmentList().Add()
    segmentList.Weight().
      SetValue(200)
    typeA := segmentList.Segments().Add().TypeA()
    typeA.Flags().
      SetSFlag(true)
    typeA.MplsSid().
      SetLabel(10000)
    //More segments and segments lists
  ```
* <b><i>Ixia-C </i></b>: Support added for zero and custom checksum in `TCP/UDP/ICMPv4/v6/IPv4/GRE` packet templates in flows.
  ```go
    udp := cfg.Flows().Add().Packet().Add().Udp()
    udp.Checksum().SetCustom(0)
  ```
* <b><i>Ixia-C </i></b>: DPDK version upgraded from v21.11 to v23.11 for standalone `ixia-c-traffic-engine` container based deployment in DPDK mode.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for IPv4/v6 route ranges with varying number of `communities`/`extended_communities` for BGP/BGP+ peers.
  ```go
    route.Communities().Add().
      SetAsNumber(65534).
      SetAsCustom(20410).
      SetType(gosnappi.BgpCommunityType.MANUAL_AS_NUMBER)
  ```

# Bug Fix(s)

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where sometimes fetching ISIS `get_states` would result in `Error occurred while fetching isis lsps states:Index was outside the bounds of the array` exception.
* <b><i>Ixia-C, Ixia Chassis & Appliances(Novus, AresOne), UHD400</i></b>: Issue is fixed where sometimes misleading warnings were being returned from `set_config` when running consecutive `replay_updates` tests with different types of BGP peers configured(iBGP/eBGP).
* <b><i>Ixia-C </i></b>: Memory leak fixed for BGPv4/v6 peers with large number of routes configured.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values.
* <b><i>UHD400</i></b>: Port statistics are not getting cleared on `SetConfig`.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.1.0-21

> 29th March, 2024

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [1.1.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.1.0/artifacts/openapi.yaml) |
| snappi                     | [1.1.1](https://pypi.org/project/snappi/1.1.1)                                                                                              |
| gosnappi                   | [1.1.1](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.1.1)                                                        |
| keng-controller            | [1.1.0-21](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                       |
| ixia-c-traffic-engine      | [1.6.0.109](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                |
| keng-app-usage-reporter    | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.375](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                              |
| keng-layer23-hw-server     | [1.1.0-6](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                 |
| keng-operator              | [0.3.28](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                           |
| otg-gnmi-server            | [1.13.14](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                        |
| ixia-c-one                 | [1.1.0-21](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                           |
| UHD400                     | [1.2.4](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.2/1.2.4/artifacts.tar)                                  |

# Release Features(s)

* <b><i>Ixia Chassis & Appliances(Novus + AresOne)</i></b>: Support added for BGP/BGP+ update replay. This feature can be used to configure the BGP/BGP+ peer to send series of updates containing advertised or withdrawn IPv4/v6 unicast routes.

  ```go
    updateReplayBlock := bgpPeer.ReplayUpdates().StructuredPdus()
    adv := updateReplayBlock.Updates().Add()
    adv.PathAttributes().SetOrigin(gosnappi.BgpAttributesOrigin.IGP)
    adv.PathAttributes().AsPath().
          FourByteAsPath().
          Segments().
          Add().
          SetType(gosnappi.BgpAttributesFourByteAsPathSegmentType.AS_SEQ).
          SetAsNumbers([]uint32{2222, 1113, 7000, 80000})

    adv.PathAttributes().Community().Add().CustomCommunity().SetAsNumber(65534).SetCustom("4FBA")
    adv.PathAttributes().Community().Add().CustomCommunity().SetAsNumber(65534).SetCustom("AAAA")
    ....
    adv.PathAttributes().MpReach(). NextHop().SetIpv4("1.1.1.2")
    ipv4_unicast_routes_adv := adv.PathAttributes().MpReach().Ipv4Unicast() 
    ipv4_unicast_routes_adv.Add().SetAddress("10.10.10.10").SetPrefix(32)
    ...  
  ```
* <b><i>UHD400</i></b>: Support added for setting ports state using `set_control_state.port.link.state=up/down`.
* <b><i>snappi</i></b>: support added for python `v3.12`.

# Bug Fix(s)

* <b><i>Ixia-C</i></b>: Issue where BGP/BGP+ sessions were intermittently flapping for large number of routes such as 1 million is fixed.
* <b><i>Ixia-C</i></b>: Issue where if `priority` bits were set in VLAN header for incoming ISIS PDUs session was not coming up is fixed.
* <b><i>Ixia Chassis & Appliances(AresOne)</i></b>: Issue where port stats were not coming for port type `TA1-KD08D` of AresOne is fixed.
* <b><i>UHD400</i></b>: Intermittent issue where `rx` counters were not being incremented for flow stats is fixed.

#### Known Issues

* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values.
* <b><i>UHD400</i></b>: Port statistics are not getting cleared on `SetConfig`.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.1.0-12

> 22nd March, 2024

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [1.1.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.1.0/artifacts/openapi.yaml) |
| snappi                     | [1.1.0](https://pypi.org/project/snappi/1.1.0)                                                                                              |
| gosnappi                   | [1.1.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.1.0)                                                        |
| keng-controller            | [1.1.0-12](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                       |
| ixia-c-traffic-engine      | [1.6.0.109](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                |
| keng-app-usage-reporter    | [0.0.1-52](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.370](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                              |
| keng-layer23-hw-server     | [1.1.0-5](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                 |
| keng-operator              | [0.3.28](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                           |
| otg-gnmi-server            | [1.13.13](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                        |
| ixia-c-one                 | [1.1.0-12](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                           |
| UHD400                     | [1.2.3](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.2/1.2.3/artifacts.tar)                                  |

# Release Features(s)

* <b><i>UHD400</i></b>: Support for LAG and LACP protocol is added.

  - LACP parameters are supported as per LAG/LACP section in OTG model `<a href="https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v1.1.0/openapi.yaml"><img alt="Release v1.1.0" src="https://img.shields.io/badge/release-v1.1.0-brightgreen">``</a>`
  - Per Port LACP Metrics can be retrieved using GNMI as per otg-models-yang `<a href="https://github.com/open-traffic-generator/models-yang/blob/main/artifacts/open-traffic-generator-lacp.txt">`details`</a>`.
  - Per LAG Metrics can be retrieved using GNMI as per otg-models-yang `<a href="https://github.com/open-traffic-generator/models-yang/blob/main/artifacts/open-traffic-generator-lag.txt">`details`</a>`.
* <b><i>UHD400</i></b>: Support for data traffic over LAG is added for `rx` ports.

#### Known Issues

* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values.
* <b><i>UHD400</i></b>: Port statistics are not getting cleared on `SetConfig`.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.1.0-10

> 20th March, 2024

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [1.1.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.1.0/artifacts/openapi.yaml) |
| snappi                     | [1.1.0](https://pypi.org/project/snappi/1.1.0)                                                                                              |
| gosnappi                   | [1.1.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.1.0)                                                        |
| keng-controller            | [1.1.0-10](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                       |
| ixia-c-traffic-engine      | [1.6.0.109](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                |
| keng-app-usage-reporter    | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.370](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                              |
| keng-layer23-hw-server     | [1.1.0-5](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                 |
| keng-operator              | [0.3.28](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                           |
| otg-gnmi-server            | [1.13.12](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                        |
| ixia-c-one                 | [1.1.0-10](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                           |
| UHD400                     | [1.1.1](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.1/1.1.1/artifacts.tar)                                  |

# Release Features(s)

* <b><i>Ixia-C & UHD400</i></b>: Support added for BGP/BGP+ update replay. This feature can be used to configure the BGP/BGP+ peer to send series of updates containing advertised or withdrawn IPv4/v6 unicast routes.

  ```go
    updateReplayBlock := bgpPeer.ReplayUpdates().StructuredPdus()
    adv := updateReplayBlock.Updates().Add()
    adv.PathAttributes().SetOrigin(gosnappi.BgpAttributesOrigin.IGP)
    adv.PathAttributes().AsPath().
          FourByteAsPath().
          Segments().
          Add().
          SetType(gosnappi.BgpAttributesFourByteAsPathSegmentType.AS_SEQ).
          SetAsNumbers([]uint32{2222, 1113, 7000, 80000})
    ....
    adv.PathAttributes().MpReach(). NextHop().SetIpv4("1.1.1.2")
    ipv4_unicast_routes_adv := adv.PathAttributes().MpReach().Ipv4Unicast() 
    ipv4_unicast_routes_adv.Add().SetAddress("10.10.10.10").SetPrefix(32)
    ...  
  ```

  - custom attributes can be added in following manner.

  ```go
    adv1.PathAttributes().
            OtherAttributes().Add().
            SetFlagOptional(true).
            SetFlagTransitive(true).
            SetType(8).
            SetRawValue("04ffff0007")
  ```

  - Complete custom update packet can be added by using `RawBytes` option as shown below.

  ```go
    updateReplayBlock := d1BgpIpv4Interface1Peer1.ReplayUpdates().RawBytes()
        adv1 := updateReplayBlock.Updates().Add()
        adv1.SetUpdateBytes("400101004002004005040")
  ```
* <b><i>Ixia-C</i></b>: Value-list support added for IPv4 `dscp` field.

  ```go
    flowEth := flow.Packet().Add().Ethernet()
    .... 
    ipv4 := flow.Packet().Add().ipv4()
      ipv4.Src().SetValue(srcAddr)
      ipv4.Dst().SetValue(dstAddr)
      ipv4.Priority().Dscp().Phb().SetValues([]uint32{10,12,14,18 ...})
  ```
* <b><i>OTG-gNMI-Server</i></b>: Support added for `InUpdates`, `OutUpdates`, `InOpens`, `OutOpens`, `InNotifications` and `OutNotifications` for gNMI path `/bgp-peers/bgp-peer/state/counters`.

# Bug Fix(s)

* <b><i>Ixia Chassis & Appliances(Novus + AresOne)</i></b>: Issue where for protocol over LAG scenarios (e.g. BGP over LAG) `get_metrics` was returning empty protocol metrics, is fixed.
* <b><i>Ixia-C</i></b>: Issue where `get_states.ipv4/v6_neighbors` for interfaces created over LAG was failing, is now fixed.
* <b><i>Ixia-C</i></b>: Issue where `peers[i].advanced.time_to_live` attribute was not working as expected for BGPv4 peers is fixed.

#### Known Issues

* <b><i>UHD400</i></b>: `values` for fields in flow packet headers can be created with maximum length of 1000 values.
* <b><i>UHD400</i></b>: Port statistics are not getting cleared on `SetConfig`.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.0.0-104

> 1st March, 2024

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [1.0.2](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.0.2/artifacts/openapi.yaml) |
| snappi                     | [1.0.2](https://pypi.org/project/snappi/1.0.2)                                                                                              |
| gosnappi                   | [1.0.2](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.0.2)                                                        |
| keng-controller            | [1.0.0-104](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                      |
| ixia-c-traffic-engine      | [1.6.0.109](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                |
| keng-app-usage-reporter    | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.367](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                              |
| keng-layer23-hw-server     | [1.0.2-4](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                 |
| keng-operator              | [0.3.28](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                           |
| otg-gnmi-server            | [1.13.10](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                        |
| ixia-c-one                 | [1.0.1-104](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                          |
| UHD400                     | [1.1.1](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.1/1.1.1/artifacts.tar)                                  |

# Release Features(s)

* <b><i>UHD400</i></b>: Value-list support added for IPv6 flow label.

  ```go
    flowEth := flow.Packet().Add().Ethernet()
    .... 
    ipv6 := flow.Packet().Add().Ipv6()
      ipv6.Src().SetValue(srcAddr)
      ipv6.Dst().SetValue(dstAddr)
      ipv6.FlowLabel().SetValues([]uint32{1000,2000, ...})
  ```
* <b><i>UHD400</i></b>: Support added for egress tracking on DSCP field in IPv4 traffic header using Priority.Raw field with appropriate offsets.

  ```go
    eth := flow.EgressPacket().Add().Ethernet()
    ipv4 := flow.EgressPacket().Add().Ipv4()
    ipv4PhbTag := ipv4.Priority().Raw().MetricTags().Add()
    ipv4PhbTag.SetName("flow_ipv4_dscp_phb")
    ipv4PhbTag.SetOffset(0)
    ipv4PhbTag.SetLength(6)
      ipv4EcnTag := ipv4.Priority().Raw().MetricTags().Add()
    ipv4EcnTag.SetName("flow_ipv4_dscp_ecn")
    ipv4EcnTag.SetOffset(6)
    ipv4EcnTag.SetLength(2)
  ```
* <b><i>Ixia Chassis & Appliances(Novus + AresOne), Ixia-C and UHD400</i></b>: Support added for partial Start / Stop for ISIS .

  ```go
    s := gosnappi.NewControlState()
    isisRouters := s.Protocol().Isis().Routers()      
    isisRouters.SetRouterNames(routerNames).SetState("up/down")
    _ , err := client.Api().SetControlState(s)
  ```
* <b><i>Ixia Chassis & Appliances(Novus + AresOne)</i></b>: Support added for partial Start / Stop for BGP.

  ```go
    s := gosnappi.NewControlState()
    bgpPeers := s.Protocol().Bgp().Peers()      
    bgpPeers.SetPeerNames(peerNames).SetState("up/down")
    _ , err := client.Api().SetControlState(s)
  ```
* <b><i>Ixia Chassis & Appliances(Novus + AresOne) and Ixia-C</i></b>: Support for all objects including ERO and RRO are now available for RSVP packet header.

  - User can encode `rsvp` packet using `flows` and invoke `set_control_state.traffic.flow_transmit` to transmit the `rsvp` packets.

  ```go
    f1.Packet().Add().Ethernet()
    ip := f1.Packet().Add().Ipv4()
    ip.Options().Add().SetChoice("router_alert")
    rsvp := f1.Packet().Add().Rsvp()
    rsvpPathMsg := rsvp.MessageType().Path()
    session := rsvpPathMsg.Objects().Add().ClassNum().Session().CType().LspTunnelIpv4()
    session.Ipv4TunnelEndPointAddress().SetValue("2.2.2.2")
    session.TunnelId().SetValue(1)
    session.ExtendedTunnelId().AsIpv4().SetValue("1.1.1.1")
    rsvpHop := rsvpPathMsg.Objects().Add().ClassNum().RsvpHop().CType().Ipv4()
    rsvpHop.Ipv4Address().SetValue("1.1.2.1")
    rsvpPathMsg.Objects().Add().ClassNum().TimeValues()
    rsvpPathMsg.Objects().Add().ClassNum().LabelRequest()
    ero := rsvpPathMsg.Objects().Add().ClassNum().ExplicitRoute().CType().Type1()
    ero.Subobjects().Add().Type().Ipv4Prefix().Ipv4Address().SetValue("1.1.3.1")
    ero.Subobjects().Add().Type().Ipv4Prefix().Ipv4Address().SetValue("1.1.4.1")
    sessionAttribute := rsvpPathMsg.Objects().Add().ClassNum().SessionAttribute().CType().LspTunnel()
    sessionAttribute.SetSessionName("otg_test_port")
    senderTemplate := rsvpPathMsg.Objects().Add().ClassNum().SenderTemplate().CType().LspTunnelIpv4()
    senderTemplate.Ipv4TunnelSenderAddress().SetValue("1.1.1.1")
    senderTemplate.LspId().SetValue(1)
    senderTspec := rsvpPathMsg.Objects().Add().ClassNum().SenderTspec().CType().IntServ()
    senderTspec.MaximumPacketSize().SetValue(1500)
    senderTspec.SetPeakDataRate(1e+10)
    rro := rsvpPathMsg.Objects().Add().ClassNum().RecordRoute().CType().Type1()
    rro.Subobjects().Add().Type().Ipv4Address().Ipv4Address().SetValue("1.1.1.1")
    rro.Subobjects().Add().Type().Ipv4Address().Ipv4Address().SetValue("1.1.2.1")
  ```

  - Note:
    - Variable field values within the flow using `increment`, `decrement` and `values` are not supported for `rsvp` fields.
    - Tracking should not be enabled if intention is for device under test to consume the generated packets.

# Bug Fix(s)

* <b><i>Ixia-C and UHD400</i></b>: Intermittent issue is fixed where for certain ISIS L1+L2 test scenarios, ISIS Hello PDUs were not being transmitted from test ports.
* <b><i>Ixia-C and UHD400</i></b>: Potential deadlock during `SetConfig` related to creation of interfaces is fixed.
* <b><i>Ixia-C and UHD400</i></b>: Intermittent issue is fixed where ixia-c-protocol-engine container was restarting during BGP session establishment in certain scenarios.
* <b><i>Ixia Chassis & Appliances(AresOne)</i></b>: Issue where `SetConfig` returns error `Object reference not set to an instance of an object.` for AresOne ports (QSFP-DD-400GE+200G+100G+50G) is fixed.
* <b><i>Ixia Chassis & Appliances(Novus + AresOne)</i></b>: Issue where `SetConfig` returns error `Somehow <lag_name> not available within BGP portData` for BGP over LAG is fixed (Please refer to Known Issues section for issue related to BGP metrics returning empty values for BGP over LAG scenario).

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus + AresOne)</i></b>: For protocol over LAG scenarios (e.g. BGP over LAG) `get_metrics` is returning empty protocol metrics.
* <b><i>Ixia-C</i></b>: Get neighbor states for a LAG member port fails.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.0.0-92

> 22nd February, 2024

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [1.0.1](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.0.1/artifacts/openapi.yaml) |
| snappi                     | [1.0.1](https://pypi.org/project/snappi/1.0.1)                                                                                              |
| gosnappi                   | [1.0.1](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v1.0.1)                                                        |
| keng-controller            | [1.0.0-92](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                       |
| ixia-c-traffic-engine      | [1.6.0.109](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                |
| keng-app-usage-reporter    | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.360](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                              |
| keng-layer23-hw-server     | [1.0.1-4](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                 |
| keng-operator              | [0.3.28](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                           |
| otg-gnmi-server            | [1.13.9](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                         |
| ixia-c-one                 | [1.0.1-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                            |
| UHD400                     | [1.1.1](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.1/1.1.1/artifacts.tar)                                  |

# Release Features(s)

* <b><i>UHD400</i></b>: Enabling metric_tags for egress tracking is now supported for ethernet.src/ dst, vlan.id, vlan.priority, ipv4.src/ dst, ipv4.precedence, ipv6.src/ dst, ipv6.traffic_class

  ```go
  eth := flow.EgressPacket().Add().Ethernet()
  ipv4 := flow.EgressPacket().Add().Ipv4()
  ipv4Tag := ipv4.Dst().MetricTags().Add()
  ipv4Tag.SetName("flow_ipv4_dst")
  ipv4Tag.SetOffset(22)
  ipv4Tag.SetLength(10)
  ```

  - Limitations:
    - Maximum of 10 tracking bits is supported.
    - Only a single flow is supported when egress tracking is enabled, except when the tracking header field is Vlan.priority, IPv4.precedence or IPv6.traffic_class. Multiple flows are supported when tracking is enabled on these fields.
    - Tracking is supported on the last 10 bits of header fields, except for IPv4 src/ dst where first 5 bit tracking is also supported.
* <b><i>UHD400</i></b>: Support is added for `values` on header fields ethernet.src /dst, ipv4.src /dst, ipv6.src /dst, vlan.id, tcp.src_port, tcp.dst_port, udp.src_port, udp.dst_port.
* <b><i>Ixia-C</i></b>: Support added for `rsvp` Path Message PDU in raw traffic.

  - User can encode `rsvp` packet using `flows` and invoke `set_control_state.traffic.flow_transmit` to transmit the `rsvp` packets.

  ```go
    f1.Packet().Add().Ethernet()
    ip := f1.Packet().Add().Ipv4()
    ip.Options().Add().SetChoice("router_alert")
    rsvp := f1.Packet().Add().Rsvp()
    rsvpPathMsg := rsvp.MessageType().Path()
    session := rsvpPathMsg.Objects().Add().ClassNum().Session().CType().LspTunnelIpv4()
    session.Ipv4TunnelEndPointAddress().SetValue("2.2.2.2")
    session.TunnelId().SetValue(1)
    session.ExtendedTunnelId().AsIpv4().SetValue("1.1.1.1")
    rsvpHop := rsvpPathMsg.Objects().Add().ClassNum().RsvpHop().CType().Ipv4()
    rsvpHop.Ipv4Address().SetValue("1.1.2.1")
    rsvpPathMsg.Objects().Add().ClassNum().TimeValues()
    rsvpPathMsg.Objects().Add().ClassNum().LabelRequest()
    sessionAttribute := rsvpPathMsg.Objects().Add().ClassNum().SessionAttribute().CType().LspTunnel()
    sessionAttribute.SetSessionName("otg_test_port")
    senderTemplate := rsvpPathMsg.Objects().Add().ClassNum().SenderTemplate().CType().LspTunnelIpv4()
    senderTemplate.Ipv4TunnelSenderAddress().SetValue("1.1.1.1")
    senderTemplate.LspId().SetValue(1)
    senderTspec := rsvpPathMsg.Objects().Add().ClassNum().SenderTspec().CType().IntServ()
    senderTspec.MaximumPacketSize().SetValue(1500)
    senderTspec.SetPeakDataRate(1e+10)
  ```

  - Note:
    - Variable field values within the flow using `increment`, `decrement` and `values` are not supported for `rsvp` fields.
    - Optional objects `ClassNum().ExplicitRoute()` and `ClassNum().RecordRoute()` are not yet supported.
    - Tracking should not be enabled if intention is for device under test to consume the generated packets.

# Bug Fix(s)

* <b><i>keng-operator</i></b>: Issue is fixed where `Ixia-C` containers would incorrectly signal readiness even when containers were not fully started in kne deployment, resulting in `SetConfig` and licensing errors.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue is fixed where `SetConfig` fails for a traffic flow where inner header (v4/v6) has DSCP value set.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v1.0.0-7

> 5th February, 2024

#### About

This release introduces `snappi v1.0` and `keng-controller v1.0`.
Backwards API compatibility will be maintained within  `1.x` versions of Open Traffic Generator, `go-snappi` and `snappi` APIs.

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [1.0.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v1.0.0/artifacts/openapi.yaml) |
| snappi                     | [1.0.0](https://pypi.org/project/snappi/1.0.0)                                                                                              |
| gosnappi                   | [1.0.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.13.7)                                                       |
| keng-controller            | [1.0.0-7](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                        |
| ixia-c-traffic-engine      | [1.6.0.109](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                |
| keng-app-usage-reporter    | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.358](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                              |
| keng-layer23-hw-server     | [1.0.0-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                 |
| keng-operator              | [0.3.22](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                           |
| otg-gnmi-server            | [1.13.8](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                         |
| ixia-c-one                 | [1.0.0-7](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                            |
| UHD400                     | [1.0.28](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.0/1.0.28/artifacts.tar)                                |

# Release Features(s)

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for `snmpv2c` raw traffic.

  - User can encode `snmpv2c` packet using `flows` and invoke `set_control_state.traffic.flow_transmit` to transmit the `snmpv2c` packets.

  ```go
    flowEth := flow.Packet().Add().Ethernet()
    .... 
    flowIp := flow.Packet().Add().Ipv4()
    ....
    flowUdp := flow.Packet().Add().Udp()
    ....
    flowUdp.DstPort().SetValue(uint32(161)) // 161 = SNMP
    flowSnmpv2c := flow.Packet().Add().Snmpv2C()
    pdu := flowSnmpv2c.Data().GetRequest()
    pdu.RequestId().SetValue(77777)
    varBinds := pdu.VariableBindings().Add()
    varBinds.SetObjectIdentifier(
      "1.3.6....",
    )
  ```

  Note: Variable field values within the same flow using `increment`, `decrement` and `values` are not supported for `snmpv2c` fields.
* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for `AresOne-M 800G`` load modules. For using this, `IXOS 10.00 `must be installed on the chassis. For other load modules, it will continue to work with`IXOS 9.20 and 9.30` setups.

# Bug Fix(s)

* <b><i>Ixia-C</i></b>: Issue where `set_control_state.port.link.state` was not working when applied to member ports of a LAG is now fixed.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v0.1.0-222

> 19th January, 2024

#### About

This build includes new features and bug fixes.

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [0.13.7](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.13.7/artifacts/openapi.yaml) |
| snappi                     | [0.13.7](https://pypi.org/project/snappi/0.13.7)                                                                                              |
| gosnappi                   | [0.13.7](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.13.7)                                                        |
| keng-controller            | [0.1.0-222](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                        |
| ixia-c-traffic-engine      | [1.6.0.109](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                  |
| keng-app-usage-reporter    | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                                 |
| ixia-c-protocol-engine     | [1.00.0.355](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                                |
| keng-layer23-hw-server     | [0.13.7-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                  |
| keng-operator              | [0.3.15](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                             |
| otg-gnmi-server            | [1.13.7](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                           |
| ixia-c-one                 | [0.1.0-222](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                            |
| UHD400                     | [1.0.28](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.0/1.0.28/artifacts.tar)                                  |

# Release Features(s)

* <b><i>Ixia-C</i></b>: Support added for `snmpv2c` raw traffic.

  - User can encode `snmpv2c` packet using `flows` and invoke `set_control_state.traffic.flow_transmit` to transmit the `snmpv2c` packets.

  ```go
    flowEth := flow.Packet().Add().Ethernet()
    .... 
    flowIp := flow.Packet().Add().Ipv4()
    ....
    flowUdp := flow.Packet().Add().Udp()
    ....
    flowUdp.DstPort().SetValue(uint32(161)) // 161 = SNMP
    flowSnmpv2c := flow.Packet().Add().Snmpv2C()
    pdu := flowSnmpv2c.Data().GetRequest()
    pdu.RequestId().SetValue(77777)
    varBinds := pdu.VariableBindings().Add()
    varBinds.SetObjectIdentifier(
      "1.3.6....",
    )
  ```

  Note: Variable field values within the same flow using `increment`, `decrement` and `values` are not supported for `snmpv2c` fields.
* <b><i>Ixia-C</i></b>: Support added for `ipv4.options` in `ipv4` header of raw traffic.

  - `router_alert` option allows devices to intercept packets not addressed to them directly as defined in RFC2113.
  - `custom` option is provided for to be able to configure user defined `ipv4.options` as needed.

  ```go
    // Sample of router_alert option:
    ip.Options().Add().SetChoice("router_alert")

    // Sample of user defined custom TLV options (Stream ID)
    ipOptionCustom := ip.Options().Add().SetChoice("custom")
    ipOptionCustom.Custom().Type().CopiedFlag().SetChoice("value").SetValue(0)
    ipOptionCustom.Custom().Type().OptionClass().SetChoice("value").SetValue(0)
    ipOptionCustom.Custom().Type().OptionNumber().SetChoice("value").SetValue(8)

    ipOptionCustom.Custom().Length().SetChoice("value").SetValue(4)
    ipOptionCustom.Custom().SetValue("0088")
  ```
* <b><i>Ixia-C</i></b>: Support added to enable/disable LACP sessions on the fly.

  ```go
    lagOnlyStart := port2.NewControlState().
        SetChoice(gosnappi.ControlStateChoice.PROTOCOL)
    lagMembers := lagOnlyStart.Protocol().
        Lacp().
        MemberPorts()
    lagMembers.
        SetState(gosnappi.StateProtocolLacpMemberPortsState.UP)
  ```

# Bug Fix(s)

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Issue where egress tracking(`metric_tags`) was returning an error when trying to track on 'ipv4.priority.raw'(for DSCP) is fixed.
* <b><i>Ixia-C</i></b>: Issue where `BGP` AS4 number was being logged incorrectly in `ixia-c-protocol-engine` logs is fixed. [#217](https://github.com/open-traffic-generator/snappi/issues/217)
* <b><i>Ixia-C</i></b>: Couple of memory leak issues fixed in BGP seen for multiple start/stop of large number of BGP sessions on a port.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v0.1.0-158

> 21st December, 2023

#### About

This build includes new features and bug fixes.

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [0.13.4](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.13.4/artifacts/openapi.yaml) |
| snappi                     | [0.13.4](https://pypi.org/project/snappi/0.13.4)                                                                                              |
| gosnappi                   | [0.13.4](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.13.4)                                                        |
| keng-controller            | [0.1.0-158](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                        |
| ixia-c-traffic-engine      | [1.6.0.109](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                  |
| keng-app-usage-reporter    | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                                 |
| ixia-c-protocol-engine     | [1.00.0.348](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                                |
| keng-layer23-hw-server     | [0.13.4-1](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                  |
| keng-operator              | [0.3.14](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                             |
| otg-gnmi-server            | [1.13.4](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                           |
| ixia-c-one                 | [0.1.0-158](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                            |
| UHD400                     | [1.0.28](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.0/1.0.28/artifacts.tar)                                  |

# Release Features(s)

* <b><i>Ixia-C, UHD400, Ixia Chassis & Appliances(Novus, AresOne)</i></b>: Support added for BGP/BGP+ peers to use `custom` ports instead of default `179` tcp port.
  - Listen Port - TCP port number on which to accept BGP/BGP+ connections from the remote peer.
  - Neighbor Port - Destination TCP port number to be used by the BGP/BGP+ peer when initiating a session to the remote peer.

  ```go
    bgpPeer.Advanced().SetListenPort(55555)
    bgpPeer.Advanced().SetNeighborPort(55555)
  ```
* <b><i>Ixia-C</i></b>: Support added to enable/disable BGP/BGP+ peers on the fly.
  ```go
    s := gosnappi.NewControlState().             
        SetChoice(gosnappi.ControlStateChoice.PROTOCOL)
    bgpPeers := s.Protocol().Bgp().Peers()      
    bgpPeers.SetPeerNames(peerNames).
    SetState(gosnappi.StateProtocolBgpPeersState.UP/DOWN)
    _ , err := client.Api().SetControlState(s)
  ```
* Public API in `gosnappi` SDK has been cleaned up and refactored. [PR with the details](https://github.com/open-traffic-generator/snappi/pull/214)
  - `GosnappiApi` interface is now renamed to `Api` interface.
  - All public methods for creation of structs are now removed from `GosnappiApi` interface.
  - There were helper methods defined on each struct which have been reorganized or hidden.
  - Choice setter `SetChoice()` has been made private and is now implicitly set based on the `choice` property set by the user.
  - Impact on backward compatibility:
    - Updating of gosnappi to `0.13.4` or higher will need change of test programs/implementations utilizing `gosnappi` SDK.
    - If gosnappi is not updated on the client current tests will continue to work with new `keng-controller:0.1.0-158`.

# Bug Fix(s)

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If a port was in link down state, the state was not being cleared on fresh `SetConfig` for `AresOne` ports and `Novus100G` mode, affecting future tests. This issue is fixed.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v0.1.0-84

> 7th December, 2023

#### About

This build includes new features.

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [0.13.2](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.13.2/artifacts/openapi.yaml) |
| snappi                     | [0.13.2](https://pypi.org/project/snappi/0.13.2)                                                                                              |
| gosnappi                   | [0.13.2](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.13.2)                                                        |
| keng-controller            | [0.1.0-84](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                         |
| ixia-c-traffic-engine      | [1.6.0.100](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                  |
| keng-app-usage-reporter    | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                                 |
| ixia-c-protocol-engine     | [1.00.0.340](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                                |
| keng-layer23-hw-server     | [0.13.2-2](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                  |
| keng-operator              | [0.3.13](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                             |
| otg-gnmi-server            | [1.13.2](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                           |
| ixia-c-one                 | [0.1.0-84](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                             |
| UHD400                     | [1.0.27](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.0/1.0.27/artifacts.tar)                                  |

# Release Features(s)

* <b><i>Ixia-C</i></b>: Support added to trigger link `up/down` on test ports using the API `set_control_state.port.link`. This applicable only when the test port is directly connected to device under test via `veth` connection, e.g in KNE single node cluster, containerlab.
  ```go
    portStateAction := gosnappi.NewControlState()
    linkState := portStateAction.Port().Link().
                    SetPortNames([]string{port.Name()}).
                    SetState(gosnappi.StatePortLinkState.DOWN/UP)
    api.SetControlState(portStateAction)
  ```

  - It removes the deviation (`deviation_ate_port_link_state_operations_unsupported`) which was added in `featuresprofile` tests for no supporting the LinkState trigger in <b><i>Ixia-C</i></b>.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v0.1.0-81

> 24th November, 2023

#### About

This build includes new features and bug fixes.

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [0.13.2](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.13.2/artifacts/openapi.yaml) |
| snappi                     | [0.13.2](https://pypi.org/project/snappi/0.13.2)                                                                                              |
| gosnappi                   | [0.13.2](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.13.2)                                                        |
| keng-controller            | [0.1.0-81](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                         |
| ixia-c-traffic-engine      | [1.6.0.100](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                  |
| keng-app-usage-reporter    | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                                 |
| ixia-c-protocol-engine     | [1.00.0.339](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                                |
| keng-layer23-hw-server     | [0.13.2-2](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                  |
| keng-operator              | [0.3.13](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                             |
| otg-gnmi-server            | [1.13.2](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                           |
| ixia-c-one                 | [0.1.0-81](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                             |
| UHD400                     | [1.0.27](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.0/1.0.27/artifacts.tar)                                  |

# Release Features(s)

* Support for BGP/BGP+ passive mode <b><i>Ixia-C, UHD400 and Ixia Chassis & Appliances(Novus, AresOne)</i></b>. If `passive_mode` of a peer is set to true, it will wait for the remote peer to initiate the BGP session.

  - User needs to set `devices[i].bgp.ipv4/v6_interfaces[j].peers[k].advance.passive_mode` to `true` for enabling passive mode.
* When `layer1[i].speed` is not explicitly set, the current speed of underlying test interface shall be assumed.

  - This allows setting of `layer1` MTU in tests to run on  setups with different port speeds on <b><i>Ixia-C and Ixia Chassis & Appliances(Novus, AresOne)</i></b> without any modifications.
    ```go
      otgConfig.Layer1().Add().
          SetName("layerOne").
          SetPortNames(portNames).
          SetMtu(9000)
    ```
  - For traffic with `flow.rate.percentage` specified and `layer1[i].speed` not specified, the rate is now automatically calculated based on the port speed of the port from where traffic is being transmitted.

# Bug Fix(s)

* Issue where `devices[i].bgp.ipv4/v6_interfaces[j].peers[k].v4/v6_routes[m].communities` was not being sent properly for <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b> is now fixed.

#### Known Issues

* <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>: If `keng-layer23-hw-server` version is upgraded/downgraded, the ports which will be used from this container must be rebooted once before running the tests.
* <b><i>Ixia-C</i></b>: Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* <b><i>Ixia-C</i></b>: Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* <b><i>Ixia-C</i></b>: The metric `loss` in flow metrics is currently not supported.
* <b><i>Ixia-C</i></b>: When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v0.1.0-53

> 10th November, 2023

#### About

This build includes new features and bug fixes.

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [0.13.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.13.0/artifacts/openapi.yaml) |
| snappi                     | [0.13.0](https://pypi.org/project/snappi/0.13.0)                                                                                              |
| gosnappi                   | [0.13.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.13.0)                                                        |
| keng-controller            | [0.1.0-53](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                         |
| ixia-c-traffic-engine      | [1.6.0.85](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                   |
| keng-app-usage-reporter    | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                                 |
| ixia-c-protocol-engine     | [1.00.0.337](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                                |
| keng-layer23-hw-server     | [0.13.0-6](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                  |
| keng-operator              | [0.3.13](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                             |
| otg-gnmi-server            | [1.13.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                           |
| ixia-c-one                 | [0.1.0-53](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                             |
| UHD400                     | [1.0.27](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.0/1.0.27/artifacts.tar)                                  |

# Release Features(s)

* Support added for link `up/down` trigger for <b><i>UHD400</i></b>.
  ```go
    portStateAction := gosnappi.NewControlState().
                          Port().
                          Link().
                          SetPortNames([]string{"port1"}).
                          SetState(gosnappi.StatePortLinkState.DOWN)
    gosnappi.setControlState(portStateAction)
  ```
* Support added for 0x8100(Vlan) and 0x6007(Google Discovery Protocol) ether types in data plane traffic in <b><i>UHD400</i></b>.

# Bug Fix(s)

* Some tests were failing because packets were not sent on wire due to frame size of flows not being sufficient to include tracking information in <b><i>Ixia Chassis & Appliances(AresOne only)</i></b> is fixed.
* `egress` tracking on VLAN id or other fields for more than 3 bits was not working in <b><i>Ixia Chassis & Appliances(Novus, AresOne)</i></b>, is fixed.
  - `egress` tracking now supports upto 11 bits.
* Issue in ARP resolution in certain cases is now fixed in <b><i>UHD400</i></b>.

#### Known Issues

* If `keng-layer23-hw-server` version is upgraded/downgraded, the ports from Ixia Chassis & Appliances(Novus, AresOne) which will be used from this container must be rebooted once before running the tests.
* Adding more than 256 devices on a single ixia-c-port causing failure for Ixia Chassis & Appliances(Novus, AresOne).
* Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* With certain DUTs, ssh service hangs if ISIS L1 MD5 is enabled.
* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.
* [#118](https://github.com/open-traffic-generator/ixia-c/issues/118)

## Release  v0.1.0-26

> 3rd November, 2023

#### About

This build includes stability fixes.

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [0.13.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.13.0/artifacts/openapi.yaml) |
| snappi                     | [0.13.0](https://pypi.org/project/snappi/0.13.0)                                                                                              |
| gosnappi                   | [0.13.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.13.0)                                                        |
| keng-controller            | [0.1.0-26](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                         |
| ixia-c-traffic-engine      | [1.6.0.85](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                   |
| keng-app-usage-reporter    | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                                 |
| ixia-c-protocol-engine     | [1.00.0.337](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                                |
| keng-layer23-hw-server     | [0.13.0-2](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                  |
| keng-operator              | [0.3.13](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                             |
| otg-gnmi-server            | [1.13.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                           |
| ixia-c-one                 | [0.1.0-26](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                             |
| UHD400                     | [1.0.26](https://downloads.ixiacom.com/support/downloads_and_updates/public/UHD400/1.0/1.0.26/artifacts.tar)                                  |

#### Known Issues

* If `keng-layer23-hw-server` version is upgraded/downgraded, the ports from Ixia Chassis & Appliances(Novus, AresOne) which will be used from this container must be rebooted once before running the tests.
* Adding more than 256 devices on a single ixia-c-port causing failure for Ixia Chassis & Appliances(Novus, AresOne).
* Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* With certain DUTs, ssh service hangs if ISIS L1 MD5 is enabled.
* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.
* [#118](https://github.com/open-traffic-generator/ixia-c/issues/118)

## Release  v0.1.0-3

> 20th October, 2023

#### About

This build includes new features, stability and bug fixes.

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [0.13.0](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.13.0/artifacts/openapi.yaml) |
| snappi                     | [0.13.0](https://pypi.org/project/snappi/0.13.0)                                                                                              |
| gosnappi                   | [0.13.0](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.13.0)                                                        |
| keng-controller            | [0.1.0-3](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-controller)                                          |
| ixia-c-traffic-engine      | [1.6.0.85](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                   |
| keng-app-usage-reporter    | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-app-usage-reporter)                                 |
| ixia-c-protocol-engine     | [1.00.0.337](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-protocol-engine)                                |
| keng-layer23-hw-server     | [0.13.0-2](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-layer23-hw-server)                                  |
| keng-operator              | [0.3.13](https://github.com/orgs/open-traffic-generator/packages/container/package/keng-operator)                                             |
| otg-gnmi-server            | [1.13.0](https://github.com/orgs/open-traffic-generator/packages/container/package/otg-gnmi-server)                                           |
| ixia-c-one                 | [0.1.0-3](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                              |

#### Release Feature(s)

* Ixia-C now offers following existing licensed features free for community use (without requiring Keysight Licensing Solution):
  1. `ixia-c-protocol-engine`, which enables control plane emulation in Ixia-C is now publicly downloadable.
  2. Emulation of one or more IPv4 and IPv6 interfaces with Address Resolution Protocol (ARP) and Neighbor Discovery (ND), respectively, is now supported.
  3. Automatic destination MAC address resolution for flows with IPv4 / IPv6 endpoints is now supported.
  4. Configuring one BGP session over IPv4 / IPv6, advertising V4 / V6 routes is now supported.
* Users exercising full feature set ([Keysight Elastic Network Generator aka KENG](https://www.keysight.com/us/en/products/network-test/protocol-load-test/keysight-elastic-network-generator.html)) will now have to subscribe to Keysight Licensing Solution. Please reach out to Keysight for more details.
* `keng-layer23-hw-server`, which facilitates control and data plane operations on **Ixia Chassis & Appliances(Novus, AresOne)** is now publicly downloadable (but can only be used with Keysight Licensing Solution)
* Support is added for overload bit and extended ipv4 reachability in `get_states` for isis_lsps in **Ixia Chassis & Appliances(Novus, AresOne)**; gNMI path for `isis_lsps`:
  ```
    +--rw isis-routers
      +--ro isis-router* [name]
          +--ro name     -> ../state/name
          +--ro state
            +--ro name?                  string
            .
            .
            +--ro link-state-database
                +--ro lsp-states
  ```

> The container image paths have changed for some Ixia-C artifacts. Please review **Build Details** for correct paths.

#### Bug Fix(s)

* Memory leak in **Ixia Chassis & Appliances(Novus, AresOne)** is fixed for long duration tests.
* `gosnappi` now correctly validates required primitive types when they're not explicitly set by users.
* IS-IS metric is no longer sent as 63 when configured as 200 (or more than 63) with wide metrics enabled on **Ixia Chassis & Appliances(Novus, AresOne)**.

#### Known Issues

* If `keng-layer23-hw-server` version is upgraded/downgraded, the ports from Ixia Chassis & Appliances(Novus, AresOne) which will be used from this container must be rebooted once before running the tests.
* Adding more than 256 devices on a single ixia-c-port causing failure for Ixia Chassis & Appliances(Novus, AresOne).
* Flow Tx is incremented for flow with tx endpoints as LAG, even if no packets are sent on the wire when all active links of the LAG are down.
* With certain DUTs, ssh service hangs if ISIS L1 MD5 is enabled.
* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.
* [#118](https://github.com/open-traffic-generator/ixia-c/issues/118)

## Release  v0.0.1-4554

> 29th September, 2023

#### About

This build includes bug fixes.

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [0.12.5](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.12.5/artifacts/openapi.yaml) |
| snappi                     | [0.12.6](https://pypi.org/project/snappi/0.12.6)                                                                                              |
| gosnappi                   | [0.12.6](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.12.6)                                                        |
| ixia-c-controller          | [0.0.1-4554](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                     |
| ixia-c-traffic-engine      | [1.6.0.85](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                   |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.331](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                     |
| ixia-c-ixhw-server         | [0.12.5-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-ixhw-server)                                      |
| ixia-c-operator            | [0.3.6](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                            |
| ixia-c-gnmi-server         | [1.12.7](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                        |
| ixia-c-one                 | [0.0.1-4554](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                           |

#### Bug Fix(s)

* `monitor.flow_metrics` will now correctly reports `bytes_tx`.
* The VLAN TPID field in flow packet header configuration is now set to correct default of 65535 when it’s not encapsulating known protocol header.

#### Known Issues

* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.
* [#118](https://github.com/open-traffic-generator/ixia-c/issues/118)

## Release  v0.0.1-4478

> 14th September, 2023

#### About

This build includes stability fixes.

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [0.12.3](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.12.3/artifacts/openapi.yaml) |
| snappi                     | [0.12.3](https://pypi.org/project/snappi/0.12.3)                                                                                              |
| gosnappi                   | [0.12.3](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.12.3)                                                        |
| ixia-c-controller          | [0.0.1-4478](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                     |
| ixia-c-traffic-engine      | [1.6.0.45](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                   |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.326](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                     |
| ixia-c-ixhw-server         | [0.12.3-2](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-ixhw-server)                                      |
| ixia-c-operator            | [0.3.6](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                            |
| ixia-c-gnmi-server         | [1.12.5](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                        |
| ixia-c-one                 | [0.0.1-4478](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                           |

#### Known Issues

* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.
* [#118](https://github.com/open-traffic-generator/ixia-c/issues/118)

## Release  v0.0.1-4435

> 1st September, 2023

#### About

This build includes bug fixes.

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [0.12.2](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.12.2/artifacts/openapi.yaml) |
| snappi                     | [0.12.2](https://pypi.org/project/snappi/0.12.2)                                                                                              |
| gosnappi                   | [0.12.2](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.12.2)                                                        |
| ixia-c-controller          | [0.0.1-4435](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                     |
| ixia-c-traffic-engine      | [1.6.0.35](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                   |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.325](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                     |
| ixia-c-ixhw-server         | [0.12.2-2](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-ixhw-server)                                      |
| ixia-c-operator            | [0.3.4](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                            |
| ixia-c-gnmi-server         | [1.12.4](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                        |
| ixia-c-one                 | [0.0.1-4435](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                           |
| `                          |                                                                                                                                            |

#### Bug Fix(s)

* `set_config` fails with `unsuccessful Response: RX runtime not configured for port: ` if large port testbed is used on subsequent test runs is fixed.

#### Known Issues

* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.
* [#118](https://github.com/open-traffic-generator/ixia-c/issues/118)

## Release  v0.0.1-4399

> 21st August, 2023

#### About

This build includes new features.

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [0.12.1](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.12.1/artifacts/openapi.yaml) |
| snappi                     | [0.12.1](https://pypi.org/project/snappi/0.12.1)                                                                                              |
| gosnappi                   | [0.12.1](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.12.1)                                                        |
| ixia-c-controller          | [0.0.1-4399](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                     |
| ixia-c-traffic-engine      | [1.6.0.35](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                   |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.320](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                     |
| ixia-c-ixhw-server         | [0.12.1-2](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-ixhw-server)                                      |
| ixia-c-operator            | [0.3.4](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                            |
| ixia-c-gnmi-server         | [1.12.2](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                        |
| ixia-c-one                 | [0.0.1-4399](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                           |
| `                          |                                                                                                                                            |

# Release Feature(s)

* Support for deprecated control, action and update APIs (`set_transmit_state`, `set_link_state`, `set_capture_state`, `update_flows`, `set_route_state`, `send_ping`, `set_protocol_state`, `set_device_state`) have been removed. Please use following `set_control_state`, `set_control_action` and `update_config` APIs instead of the previous ones. Please refer to [go utils](https://github.com/open-traffic-generator/conformance/commit/ecffd7edf93a4e60105a263cc7a074e2abe26ae4#diff-2f28df5cf5ed455b[…]c48b9ac5ef7ac25e5a018a) and [python utils](https://github.com/open-traffic-generator/conformance/commit/ecffd7edf93a4e60105a263cc7a074e2abe26ae4#diff-205d55e3f01484e637c6b5b597a6dfb44e74638964605a23b20d5fa72e773a38) for further details usage.
* Most properties in OTG with integer data type have been assigned correct integer format (from `uint32`, `uint64`, `int32` and `int64`). Please [click here](https://github.com/open-traffic-generator/models/pull/301) to examine all changes.
* Once you upgrade the new ixia-c release, in addition to removing the deprecated APIs from the test programs, data types of some variables in the test programs might need to be changed to avoid compilation errors.

#### Known Issues

* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.
* [#118](https://github.com/open-traffic-generator/ixia-c/issues/118)

## Release  v0.0.1-4306

> 4th August, 2023

#### About

This build includes stability fixes.

#### Build Details

| Component                  | Version                                                                                                                                      |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.11.11](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.11.11/artifacts/openapi.yaml) |
| snappi                     | [0.11.17](https://pypi.org/project/snappi/0.11.17)                                                                                              |
| gosnappi                   | [0.11.17](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.11.17)                                                        |
| ixia-c-controller          | [0.0.1-4306](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                       |
| ixia-c-traffic-engine      | [1.6.0.35](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                     |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                                 |
| ixia-c-protocol-engine     | [1.00.0.318](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                       |
| ixia-c-ixhw-server         | [0.11.11-2](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-ixhw-server)                                       |
| ixia-c-operator            | [0.3.4](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                              |
| ixia-c-gnmi-server         | [1.11.16](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                         |
| ixia-c-one                 | [0.0.1-4306](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                             |
| `                          |                                                                                                                                              |

#### Known Issues

* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.
* [#118](https://github.com/open-traffic-generator/ixia-c/issues/118)

## Release  v0.0.1-4167

> 21st July, 2023

#### About

This build includes new features.

#### Build Details

| Component                  | Version                                                                                                                                      |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.11.10](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.11.10/artifacts/openapi.yaml) |
| snappi                     | [0.11.16](https://pypi.org/project/snappi/0.11.16)                                                                                              |
| gosnappi                   | [0.11.16](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.11.16)                                                        |
| ixia-c-controller          | [0.0.1-4167](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                       |
| ixia-c-traffic-engine      | [1.6.0.35](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                     |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                                 |
| ixia-c-protocol-engine     | [1.00.0.316](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                       |
| ixia-c-ixhw-server         | [0.11.10-13](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-ixhw-server)                                      |
| ixia-c-operator            | [0.3.4](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                              |
| ixia-c-gnmi-server         | [1.11.16](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                         |
| ixia-c-one                 | [0.0.1-4167](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                             |

# Release Feature(s)

* Enabling `metric_tags` for egress tracking is now also supported on ipv6.src/dst, ipv6.traffic_class, ipv6.flow_label and ipv6.payload_length. <b><i>[Ixia-C]</i></b>
  ```go
    eth := flow.EgressPacket().Add().Ethernet()
    ipv6 := flow.EgressPacket().Add().Ipv6()
    ipv6Tag := ipv6.Dst().MetricTags().Add()
    ipv6Tag.SetName("flow_ipv6_dst")
    ipv6Tag.SetOffset(120)
    ipv6Tag.SetLength(8)
  ```
* Support is available in gNMI to fetch the drill-down statistics for egress tracking as follows <b><i>[Ixia-C]</i></b> [details](https://github.com/open-traffic-generator/models-yang/blob/main/artifacts/open-traffic-generator-flow.txt):
  ```
    1. Flow level metrics + Tagged Metrics:
        example path: "flows/flow[name=f1]“
    2. Only Flow level metrics:
        example path: "flows/flow[name=f1]/state“
    3. Only Tagged metrics 
        example path: "flows/flow[name=f1]/tagged-metrics“
    4. Filtered Tagged metrics: 
        example path: "flows/flow[name=f1]/tagged-metrics/tagged-metric[name-value-pairs=flow_ipv6_dst=0x2]”
  ```

# Bug Fix(s)

* For `flow.duration.continuous` type of traffic in Ixia-C, intermittent issue where last few packets in a traffic flow were not accounted for in `flow_metrics.frames_rx` statistics after stopping a flow is fixed.
* Proper error mesage is propagated to user if user has used community edition of Ixia-C (instead of licensed edition) and invoked any API/Configuration not supported by it.
  example: `Device configuration is not supported in free version of controller.`

#### Known Issues

* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.
* [#118](https://github.com/open-traffic-generator/ixia-c/issues/118)

## Release  v0.0.1-4139

> 29th June, 2023

#### About

This build includes new features.

#### Build Details

| Component                  | Version                                                                                                                                      |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.11.10](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.11.10/artifacts/openapi.yaml) |
| snappi                     | [0.11.16](https://pypi.org/project/snappi/0.11.16)                                                                                              |
| gosnappi                   | [0.11.16](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.11.16)                                                        |
| ixia-c-controller          | [0.0.1-4139](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                       |
| ixia-c-traffic-engine      | [1.6.0.35](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                     |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                                 |
| ixia-c-protocol-engine     | [1.00.0.315](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                       |
| ixia-c-ixhw-server         | [0.11.10-2](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-ixhw-server)                                       |
| ixia-c-operator            | [0.3.1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                              |
| ixia-c-gnmi-server         | [1.11.16](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                         |
| ixia-c-one                 | [0.0.1-4139](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                             |

# Release Features(s)

* Support added for multiple Rx endpoints both port traffic.

  ```go
  // Port Traffic
  flow.SetName("flow:p1->p2,p3").
    TxRx().Port().
    SetTxName("p1").
    SetRxNames([]string{"p2", "p3"})
  ```
* Support added for Rx port disaggregation of flow metrics.

  ```go
  flow := config.Flows().Add().SetName("flow")
  flow.Metrics(). PredefinedMetricTags().SetRxName(true)
  ```

  ```json
  // gNMI state fetch on flows will show the drilldown as given below
  "updates": [
    {
    "Path": "flows/flow[name=f1]",
    "values": {
      "flows/flow": {
      "open-traffic-generator-flow:name": "f1",
      "open-traffic-generator-flow:state": {                     // Contains the aggregated per-flow stats
        ....
      },
      "open-traffic-generator-flow:tag-metrics": {              // Contains the disaggregated per-flow stats
        "tag-metric": [
        {
          "name-value": "rx_name=p2",
          "state": {
            ....
            "name-value": "rx_name=p2",
            "tags": [
              {
              "tag-name": "rx_name",
              "tag-value": 
                {
                  "value-as-string": "p2",
                  "value-type": "STRING"
                }
          ....
        },
        {
          "name-value": "rx_name=p3",
          "state": {
            ....
          }
        }
      ....
    }
  ]
  ```

#### Known Issues

* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.
* [#118](https://github.com/open-traffic-generator/ixia-c/issues/118)

## Release  v0.0.1-4124

> 16th June, 2023

#### About

This build includes new features.

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [0.11.9](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.11.9/artifacts/openapi.yaml) |
| snappi                     | [0.11.15](https://pypi.org/project/snappi/0.11.14)                                                                                            |
| gosnappi                   | [0.11.15](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.11.14)                                                      |
| ixia-c-controller          | [0.0.1-4124](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                     |
| ixia-c-traffic-engine      | [1.6.0.35](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                   |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.310](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                     |
| ixia-c-ixhw-server         | [0.11.9-6](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-ixhw-server)                                      |
| ixia-c-operator            | [0.3.1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                            |
| ixia-c-gnmi-server         | [1.11.14](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                       |
| ixia-c-one                 | [0.0.1-4124](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                           |

# Release Features(s)

* Support added for weighted pairs for packet size distribution in traffic flows.
  - `predefined` packet size distributions supported are `imix`, `ipsec_imix`, `ipv6_imix`, `standard_imix`, `tcp_imix`. It can be configured as follows:
    ```go
      myFlow.Size().WeightPairs().SetPredefined(gosnappi.FlowSizeWeightPairsPredefined.IMIX)
    ```
  - Custom packet size distribution is also supported. It can configured as follows,
    ```go
      customWeightPairs := myFlow.Size().WeightPairs().Custom()
      customWeightPairs.Add().SetSize(64).SetWeight(7)
      customWeightPairs.Add().SetSize(570).SetWeight(4)
      customWeightPairs.Add().SetSize(1518).SetWeight(1)
    ```
* Support is added for egress tracking based on IPv4 total length.

#### Known Issues

* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.
* [#118](https://github.com/open-traffic-generator/ixia-c/issues/118)

## Release  v0.0.1-4080

> 2nd June, 2023

#### About

This build includes bug fix.

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [0.11.9](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.11.9/artifacts/openapi.yaml) |
| snappi                     | [0.11.15](https://pypi.org/project/snappi/0.11.14)                                                                                            |
| gosnappi                   | [0.11.15](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.11.14)                                                      |
| ixia-c-controller          | [0.0.1-4080](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                     |
| ixia-c-traffic-engine      | [1.6.0.35](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                   |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.02.21.29](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                     |
| ixia-c-ixhw-server         | [0.11.9-3](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-ixhw-server)                                      |
| ixia-c-operator            | [0.3.1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                            |
| ixia-c-gnmi-server         | [1.11.14](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                       |
| ixia-c-one                 | [0.0.1-4080](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                           |

#### Known Issues

* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.
* [#118](https://github.com/open-traffic-generator/ixia-c/issues/118)

## Release  v0.0.1-4064

> 18th May, 2023

#### About

This build includes bug fix.

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [0.11.8](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.11.8/artifacts/openapi.yaml) |
| snappi                     | [0.11.14](https://pypi.org/project/snappi/0.11.14)                                                                                            |
| gosnappi                   | [0.11.14](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.11.14)                                                      |
| ixia-c-controller          | [0.0.1-4064](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                     |
| ixia-c-traffic-engine      | [1.6.0.35](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                   |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.02.21.17](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                     |
| ixia-c-ixhw-server         | [0.11.8-12](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-ixhw-server)                                     |
| ixia-c-operator            | [0.3.1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                            |
| ixia-c-gnmi-server         | [1.11.13](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                       |
| ixia-c-one                 | [0.0.1-4064](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                           |

# Bug Fix(s)

* [Stop exposing TLS 1.0/1.1 ](https://github.com/open-traffic-generator/ixia-c/issues/125) in `ixia-c-controller`.

#### Known Issues

* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.
* [#118](https://github.com/open-traffic-generator/ixia-c/issues/118)

## Release  v0.0.1-4013

> 5th May, 2023

#### About

This build includes new features.

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [0.11.8](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.11.8/artifacts/openapi.yaml) |
| snappi                     | [0.11.14](https://pypi.org/project/snappi/0.11.14)                                                                                            |
| gosnappi                   | [0.11.14](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.11.14)                                                      |
| ixia-c-controller          | [0.0.1-4013](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                     |
| ixia-c-traffic-engine      | [1.6.0.35](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                   |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.299](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                     |
| ixia-c-ixhw-server         | [0.11.8-8](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-ixhw-server)                                      |
| ixia-c-operator            | [0.3.1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                            |
| ixia-c-gnmi-server         | [1.11.13](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                       |
| ixia-c-one                 | [0.0.1-4013](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                           |

# Release Features(s)

* Egress tracking now also supports tracking for `vlan`, `mpls` packet headers.
* Support added in `ixia-c-gnmi-server` for fetching Latency measurements.
  - User can enable latency measurement by setting `f1.Metrics().SetEnable(true).Latency().SetEnable(true)`.
    - Only `cut_through` latency mode  is supported.
  - User can fetch latency measurements using given models-yang path.
    ```
      module: open-traffic-generator-flow
      +--rw flows
        +--ro flow* [name]
            +--ro name              -> ../state/name
            +--ro state
            |  ....
            |  ....
            |  +--ro minimum-latency?   otg-types:timeticks64
            |  +--ro maximum-latency?   otg-types:timeticks64
            |  +--ro average-latency?   otg-types:timeticks64
            |  ....
            |  ....

    ```

# Bug Fix(s)

* Intermittent crash in ixia-c-controller while fetching `flow_metrics` is fixed.

#### Known Issues

* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.
* [#118](https://github.com/open-traffic-generator/ixia-c/issues/118)

## Release  v0.0.1-3927

> 24th April, 2023

#### About

This build includes new features.

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [0.11.8](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.11.8/artifacts/openapi.yaml) |
| snappi                     | [0.11.14](https://pypi.org/project/snappi/0.11.14)                                                                                            |
| gosnappi                   | [0.11.14](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.11.14)                                                      |
| ixia-c-controller          | [0.0.1-3927](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                     |
| ixia-c-traffic-engine      | [1.6.0.35](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                   |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.298](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                     |
| ixia-c-ixhw-server         | [0.11.8-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-ixhw-server)                                      |
| ixia-c-operator            | [0.3.1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                            |
| ixia-c-gnmi-server         | [1.11.10](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                       |
| ixia-c-one                 | [0.0.1-3927](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                           |

# Release Features(s)

* A new property `egress_packet` inside flow has been introduced to configure expected packet shape as it is received on the test port.
  ``go eth := flow.EgressPacket().Add().Ethernet() ipv4 := flow.EgressPacket().Add().Ipv4() ``
* A new property `metric_tags` has been introduced for fields inside headers configured in `egress_packet` to enable tracking metrics for each applicable value corresponding to a portion of or all bits inside the field.

  ```go
    ipv4Tag := ipv4.Dst().MetricTags().Add()
    ipv4Tag.SetName("flow_ipv4_dst")
    ipv4Tag.SetOffset(24)
    ipv4Tag.SetLength(8)
  ```

  - As of this release, enabling metric_tags is only supported on ethernet.src/dst, ipv4.src/dst, ipv4.tos. Support for more fields shall be added in upcoming releases.
  - Limitations:

    - The total number of tracking bits available on an ixia-c Rx port is 12 bits. Out of these some of the bits are needed for tracking flows, example 2 flows need 1 bit, 4 flows need 2 bits, 8 flows need 3 bits etc. The sum of `metric_tag.length` for each field inside each header configured in `egress_packet` cannot exceed the remaining bits available on the Rx port.
    - The total number of tracking fields that can be configured across a set of flows which have the same Rx port, is two.
* A new property is introduced in `get_metrics.flow` to fetch tagged metrics.

- User can set `get_metrics.flow.tagged_metrics.include=false` not to include `tagged_metrics` in the `flow_metrics` response.
- Specific `tagged_metrics` can be fetched by setting `get_metrics.flow.tagged_metrics.filters[i].name`.

#### Known Issues

* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.
* [#118](https://github.com/open-traffic-generator/ixia-c/issues/118)

## Release  v0.0.1-3889

> 31st March, 2023

#### About

This build includes new features.

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [0.11.4](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.11.4/artifacts/openapi.yaml) |
| snappi                     | [0.11.6](https://pypi.org/project/snappi/0.11.6)                                                                                              |
| gosnappi                   | [0.11.6](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.11.6)                                                        |
| ixia-c-controller          | [0.0.1-3889](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                     |
| ixia-c-traffic-engine      | [1.6.0.35](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                   |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.290](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                     |
| ixia-c-ixhw-server         | [0.11.4-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-ixhw-server)                                      |
| ixia-c-operator            | [0.3.1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                            |
| ixia-c-gnmi-server         | [1.11.5](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                        |
| ixia-c-one                 | [0.0.1-3889](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                           |

### Features(s)

* All API response errors over gRPC and HTTP transport can now be inspected like so:

  ```snappi
      # snippet of error handling in snappi
      try:
      # call set config
      api.set_config(payload)
      except Exception as e:
          err = api.from_exception(e)  # helper function to parse exception
          if err is not None: # exception was of otg error format
              print(err.code)
              print(err.errors)
          else: # some other exception
              print(e)
  ```

  ```gosnappi
      // gosnappi snippet for error handling
      resp, err := api.SetConfig(config)
      if err != nil {
          // helper function to parse error
          // retuns a bool with err, indicating wheather the error was of otg error format 
          errSt, ok := api.FromError(err)
          if ok {
              fmt.Println(errSt.Code())
              if errSt.errSt.HasKind() {
              fmt.Println(errSt.Kind())
              }
              fmt.Println(errSt.Errors())
          } else {
              fmt.Println(err.Error())
          }
      }
  ```

#### Known Issues

* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.
* [#118](https://github.com/open-traffic-generator/ixia-c/issues/118)

## Release  v0.0.1-3865

> 16th March, 2023

#### About

This build includes new features.

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [0.11.1](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.11.1/artifacts/openapi.yaml) |
| snappi                     | [0.11.1](https://pypi.org/project/snappi/0.11.1)                                                                                              |
| gosnappi                   | [0.11.1](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.11.1)                                                        |
| ixia-c-controller          | [0.0.1-3865](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                     |
| ixia-c-traffic-engine      | [1.6.0.35](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                   |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.283](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                     |
| ixia-c-ixhw-server         | [0.11.1-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-ixhw-server)                                      |
| ixia-c-operator            | [0.3.1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                            |
| ixia-c-gnmi-server         | [1.11.1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                        |
| ixia-c-one                 | [0.0.1-3865](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                           |

### Features(s)

* Warning messages shall now be automatically printed on STDOUT if a property or an API with status deprecated or under-review is exercised in `snappi` / `gosnappi`. This may also lead to linters raising deprecation error.
* New API endpoints `/control/state` and `/control/action` have been exposed consolidating pre-existing API endpoints inside `/control/` (now deprecated) in order to reduce API surface and introducing clean organization. Please see [snappi-tests utils](https://github.com/open-traffic-generator/snappi-tests/blob/main/tests/utils/common.py) for usage.
* API endpoints `/results/*` have now been renamed to `/monitor/*` .

#### Known Issues

* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.
* [#118](https://github.com/open-traffic-generator/ixia-c/issues/118)

## Release  v0.0.1-3841

> 3rd March, 2023

#### Announcement

`ixia-c` container images are hosted on [GitHub Container Registry](https://github.com/orgs/open-traffic-generator/packages), We stopped publishing `ixia-c` container images to [DockerHub](https://hub.docker.com/r/ixiacom).

#### About

This build includes new features.

#### Build Details

| Component                  | Version                                                                                                                                      |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.10.12](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.10.12/artifacts/openapi.yaml) |
| snappi                     | [0.10.9](https://pypi.org/project/snappi/0.10.9)                                                                                                |
| gosnappi                   | [0.10.9](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.10.9)                                                          |
| ixia-c-controller          | [0.0.1-3841](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                       |
| ixia-c-traffic-engine      | [1.6.0.35](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                     |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                                 |
| ixia-c-protocol-engine     | [1.00.0.279](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                       |
| ixia-c-ixhw-server         | [0.10.12-2](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-ixhw-server)                                       |
| ixia-c-operator            | [0.3.1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                              |
| ixia-c-gnmi-server         | [1.10.19](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                         |
| ixia-c-one                 | [0.0.1-3841](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                             |

### Features(s)

* API version compatibility check is now automatically performed between ixia-c containers upon API calls to `ixia-c-controller` . It can be disabled by booting `ixia-c-controller` container with `--disable-version-check` flag.
* API version compatibility check can now be automatically performed between `snappi`/`gosnappi` and ixia-c-controller upon API calls by enabling version check flag in API handle like so:

  - gosnappi

  ```
      api := gosnappi.NewApi()
      api.SetVersionCompatibilityCheck(true)
  ```

  - snappi

  ```
      api = snappi.api(version_check=True)
  ```

  In upcoming releases, this will be enabled by default.

#### Known Issues

* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.
* [#118](https://github.com/open-traffic-generator/ixia-c/issues/118)

## Release  v0.0.1-3807

> 17th February, 2023

#### Announcement

`ixia-c` container images are hosted on [GitHub Container Registry](https://github.com/orgs/open-traffic-generator/packages), We stopped publishing `ixia-c` container images to [DockerHub](https://hub.docker.com/r/ixiacom).

#### About

This build contains bug fixes.

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [0.10.9](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.10.9/artifacts/openapi.yaml) |
| snappi                     | [0.10.7](https://pypi.org/project/snappi/0.10.7)                                                                                              |
| gosnappi                   | [0.10.7](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.10.7)                                                        |
| ixia-c-controller          | [0.0.1-3807](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                     |
| ixia-c-traffic-engine      | [1.6.0.30](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                   |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.271](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                     |
| ixia-c-ixhw-server         | [0.10.7-8](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-ixhw-server)                                      |
| ixia-c-operator            | [0.3.1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                            |
| ixia-c-gnmi-server         | [1.10.14](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                       |
| ixia-c-one                 | [0.0.1-3807](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                           |

### Bug Fix(s)

* Concurrent API calls (where at least one call was `set_config`) to `ixia-c-controller` was resulting in crash.

#### Known Issues

* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.
* [#118](https://github.com/open-traffic-generator/ixia-c/issues/118)

## Release  v0.0.1-3767

> 2nd February, 2023

#### Announcement

`ixia-c` container images are hosted on [GitHub Container Registry](https://github.com/orgs/open-traffic-generator/packages), We stopped publishing `ixia-c` container images to [DockerHub](https://hub.docker.com/r/ixiacom).

#### About

This build contains bug fixes.

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [0.10.7](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.10.7/artifacts/openapi.yaml) |
| snappi                     | [0.10.5](https://pypi.org/project/snappi/0.10.5)                                                                                              |
| gosnappi                   | [0.10.5](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.10.5)                                                        |
| ixia-c-controller          | [0.0.1-3768](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                     |
| ixia-c-traffic-engine      | [1.6.0.29](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                   |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.271](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                     |
| ixia-c-ixhw-server         | [0.10.7-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-ixhw-server)                                      |
| ixia-c-operator            | [0.3.1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                            |
| ixia-c-gnmi-server         | [1.10.8](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                        |
| ixia-c-one                 | [0.0.1-3768](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                           |

### Bug Fix(s)

* Issue where TCP header length was not set correctly is fixed. [#117](https://github.com/open-traffic-generator/ixia-c/issues/117)

#### Known Issues

* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.
* [#118](https://github.com/open-traffic-generator/ixia-c/issues/118)

## Release  v0.0.1-3724

> 20th January, 2023

#### Announcement

`ixia-c` container images are hosted on [GitHub Container Registry](https://github.com/orgs/open-traffic-generator/packages), We stopped publishing `ixia-c` container images to [DockerHub](https://hub.docker.com/r/ixiacom).

#### About

This build contains bug fixes.

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [0.10.6](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.10.6/artifacts/openapi.yaml) |
| snappi                     | [0.10.4](https://pypi.org/project/snappi/0.10.4)                                                                                              |
| gosnappi                   | [0.10.4](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.10.4)                                                        |
| ixia-c-controller          | [0.0.1-3724](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                     |
| ixia-c-traffic-engine      | [1.6.0.24](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                   |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.256](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                     |
| ixia-c-ixhw-server         | [0.10.6-1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-ixhw-server)                                      |
| ixia-c-operator            | [0.3.1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                            |
| ixia-c-gnmi-server         | [1.10.6](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                        |
| ixia-c-one                 | [0.0.1-3722](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                           |

### Bug Fix(s)

* Payload size field in all inner headers for tunneling protocols do not take into account inner FCS is fixed. [#112](https://github.com/open-traffic-generator/ixia-c/issues/112)

#### Known Issues

* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v0.0.1-3698

> 15th December, 2022

#### Announcement

`ixia-c` container images are hosted on [GitHub Container Registry](https://github.com/orgs/open-traffic-generator/packages), We stopped publishing `ixia-c` container images to [DockerHub](https://hub.docker.com/r/ixiacom).

#### About

This build contains stability fixes.

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [0.10.5](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.10.5/artifacts/openapi.yaml) |
| snappi                     | [0.10.3](https://pypi.org/project/snappi/0.10.3)                                                                                              |
| gosnappi                   | [0.10.3](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.10.3)                                                        |
| ixia-c-controller          | [0.0.1-3698](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                     |
| ixia-c-traffic-engine      | [1.6.0.19](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                   |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.252](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                     |
| ixia-c-operator            | [0.3.1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                            |
| ixia-c-gnmi-server         | [1.10.5](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                        |
| ixia-c-one                 | [0.0.1-3698](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                           |

#### Known Issues

* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v0.0.1-3662

> 1st December, 2022

#### Announcement

`ixia-c` container images are hosted on [GitHub Container Registry](https://github.com/orgs/open-traffic-generator/packages). However we will continue publishing `ixia-c` container images to [DockerHub](https://hub.docker.com/r/ixiacom) until 18th November, 2022.

#### Build Details

| Component                  | Version                                                                                                                                    |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Open Traffic Generator API | [0.9.10](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.9.10/artifacts/openapi.yaml) |
| snappi                     | [0.9.8](https://pypi.org/project/snappi/0.9.8)                                                                                                |
| gosnappi                   | [0.9.8](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.9.8)                                                          |
| ixia-c-controller          | [0.0.1-3662](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                     |
| ixia-c-traffic-engine      | [1.6.0.19](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                   |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                               |
| ixia-c-protocol-engine     | [1.00.0.243](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                     |
| ixia-c-operator            | [0.3.0](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                            |
| ixia-c-gnmi-server         | [1.9.9](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                         |
| ixia-c-one                 | [0.0.1-3662](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                           |

### Features(s)

* `ixia-c-controller` now runs with a non-root user inside the container (instead of root user previously)
* `ixia-c-controller` now listens on non-privileged HTTPs port 8443 (instead of 443 previously)

#### Known Issues

* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v0.0.1-3619

> 10th November, 2022

#### Announcement

`ixia-c` container images are hosted on [GitHub Container Registry](https://github.com/orgs/open-traffic-generator/packages). However we will continue publishing `ixia-c` container images to [DockerHub](https://hub.docker.com/r/ixiacom) until 18th November, 2022.

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.9.1](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.9.1/artifacts/openapi.yaml) |
| snappi                     | [0.9.4](https://pypi.org/project/snappi/0.9.4)                                                                                              |
| gosnappi                   | [0.9.4](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.9.4)                                                        |
| ixia-c-controller          | [0.0.1-3619](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                   |
| ixia-c-traffic-engine      | [1.6.0.19](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                 |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                             |
| ixia-c-protocol-engine     | [1.00.0.238](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                   |
| ixia-c-operator            | [0.2.6](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                          |
| ixia-c-gnmi-server         | [1.9.7](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                       |
| ixia-c-one                 | [0.0.1-3619](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                         |

### Features(s)

* `ixia-c-controller` and `ixia-c-gnmi-server` can now accept the environment variables `HTTP_PORT` and `HTTP_SERVER` respectively, overriding the values provided for corresponding arguments `--http-port` and `--http-server`.
* `ixia-c-controller` and `ixia-c-gnmi-server` can now be run using an arbitrary UID (user ID), to support deployment in OpenShift environment.

#### Bug Fix(s)

* Fixed [#15](https://github.com/open-traffic-generator/ixia-c-operator/issues/15).

#### Known Issues

* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v0.0.1-3587

> 28th October, 2022

#### Announcement

`ixia-c` container images are hosted on [GitHub Container Registry](https://github.com/orgs/open-traffic-generator/packages). However we will continue publishing `ixia-c` container images to [DockerHub](https://hub.docker.com/r/ixiacom) until 18th November, 2022.

#### About

This build contains bug fixes.

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.9.1](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.9.1/artifacts/openapi.yaml) |
| snappi                     | [0.9.4](https://pypi.org/project/snappi/0.9.4)                                                                                              |
| gosnappi                   | [0.9.4](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.9.4)                                                        |
| ixia-c-controller          | [0.0.1-3587](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                   |
| ixia-c-traffic-engine      | [1.6.0.19](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                 |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                             |
| ixia-c-protocol-engine     | [1.00.0.236](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                   |
| ixia-c-operator            | [0.2.5](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                          |
| ixia-c-gnmi-server         | [1.9.5](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                       |
| ixia-c-one                 | [0.0.1-3587](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                         |

#### Bug Fix(s)

* [#101](https://github.com/open-traffic-generator/ixia-c/issues/101) fixed.

#### Known Issues

* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v0.0.1-3423

> 29th September, 2022

#### Announcement

`ixia-c` container images are hosted on [GitHub Container Registry](https://github.com/orgs/open-traffic-generator/packages). However we will continue publishing `ixia-c` container images to [DockerHub](https://hub.docker.com/r/ixiacom) until 18th November, 2022.

#### About

This build contains stability fixes.

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.9.1](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.9.1/artifacts/openapi.yaml) |
| snappi                     | [0.9.4](https://pypi.org/project/snappi/0.9.4)                                                                                              |
| gosnappi                   | [0.9.4](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.9.4)                                                        |
| ixia-c-controller          | [0.0.1-3423](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                   |
| ixia-c-traffic-engine      | [1.6.0.19](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                 |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                             |
| ixia-c-protocol-engine     | [1.00.0.232](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                   |
| ixia-c-operator            | [0.2.2](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                          |
| ixia-c-gnmi-server         | [1.9.5](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                       |
| ixia-c-one                 | [0.0.1-3423](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                         |

#### Known Limitations

* Supported value for `flows[i].metrics.latency.mode` is `cut_through`.
* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets.

## Release  v0.0.1-3383

> 16th September, 2022

#### Announcement

`ixia-c` container images are hosted on [GitHub Container Registry](https://github.com/orgs/open-traffic-generator/packages). However we will continue publishing `ixia-c` container images to [DockerHub](https://hub.docker.com/r/ixiacom) until 18th November, 2022.

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.9.1](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.9.1/artifacts/openapi.yaml) |
| snappi                     | [0.9.4](https://pypi.org/project/snappi/0.9.4)                                                                                              |
| gosnappi                   | [0.9.4](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.9.4)                                                        |
| ixia-c-controller          | [0.0.1-3383](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                   |
| ixia-c-traffic-engine      | [1.6.0.17](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                 |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                             |
| ixia-c-protocol-engine     | [1.00.0.225](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                   |
| ixia-c-operator            | [0.2.1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                          |
| ixia-c-gnmi-server         | [1.9.3](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                       |
| ixia-c-one                 | [0.0.1-3380](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                         |

#### Release Features(s)

* Support added for `increment` and `decrement` `values` in all `MPLS` packet header fields.
* Support added for raw traffic where `tx` and `rx` endpoints could be same.
* Support added in `traffic-engine-service` deployment to disable IPv6 networking.
  - `OPT_ENABLE_IPv6` environment flag is introduced. If it is `Yes` ipv6 networking will be enabled and if it is `No` ipv6 networking status will be unchanged.

#### Bug Fix(s)

* `get_config` is failing, if config contains TCP header. it is fixed now. [#184](https://github.com/open-traffic-generator/snappi/issues/184)

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets

## Release  v0.0.1-3182 (Latest)

> 1st September, 2022

#### Announcement

`ixia-c` container images are hosted on [GitHub Container Registry](https://github.com/orgs/open-traffic-generator/packages). However we will continue publishing `ixia-c` container images to [DockerHub](https://hub.docker.com/r/ixiacom) until 18th November, 2022.

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.9.1](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.9.1/artifacts/openapi.yaml) |
| snappi                     | [0.9.3](https://pypi.org/project/snappi/0.9.3)                                                                                              |
| gosnappi                   | [0.9.3](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.9.3)                                                        |
| ixia-c-controller          | [0.0.1-3182](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                   |
| ixia-c-traffic-engine      | [1.6.0.9](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                  |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                             |
| ixia-c-protocol-engine     | [1.00.0.217](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                   |
| ixia-c-operator            | [0.2.1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                          |
| ixia-c-gnmi-server         | [1.9.1](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                       |
| ixia-c-one                 | [0.0.1-3182](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                         |

#### Release Features(s)

* `ixia-c-controller` container now supports gRPC requests on default TCP port 40051 (alongside TCP port 8443 for HTTP) and hence `ixia-c-grpc-server` container is no longer needed.
* There has been a breaking change in OTG API to provide stronger compatibility guarantees across different `semver patch versions` of snappi and ixia-c-controller.

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets

## Release  v0.0.1-3113

> 18th August, 2022

#### Announcement

From now onwards `ixia-c` container images will be hosted on [GitHub Container Registry](https://github.com/orgs/open-traffic-generator/packages). However we will continue publishing `ixia-c` container images to [DockerHub](https://hub.docker.com/r/ixiacom) as well for the next 3 months. (until 18th November, 2022)

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.8.6](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.8.6/artifacts/openapi.yaml) |
| snappi                     | [0.8.8](https://pypi.org/project/snappi/0.8.8)                                                                                              |
| gosnappi                   | [0.8.8](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.8.8)                                                        |
| ixia-c-controller          | [0.0.1-3113](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-controller)                                   |
| ixia-c-traffic-engine      | [1.6.0.9](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-traffic-engine)                                  |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-app-usage-reporter)                             |
| ixia-c-protocol-engine     | [1.00.0.214](https://github.com/orgs/open-traffic-generator/packages/container/package/licensed%2Fixia-c-protocol-engine)                   |
| ixia-c-operator            | [0.1.95](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-operator)                                         |
| ixia-c-gnmi-server         | [1.8.13](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-gnmi-server)                                      |
| ixia-c-grpc-server         | [0.8.9](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-grpc-server)                                       |
| ixia-c-one                 | [0.0.1-3113](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                         |

#### Release Features(s)

* Support added for setting transmit state on subset of configured flows.
  https://github.com/open-traffic-generator/ixia-c/issues/56

#### Bug Fix(s)

* When flow duration is configured using `fixed_seconds`, then in some cases packet transmission does not stop after specified duration has elapsed.
  https://github.com/open-traffic-generator/ixia-c/issues/95

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.
* When flow transmit is started, transmission will be restarted on any existing flows already transmitting packets

## Release  v0.0.1-3027

> 4th August, 2022

#### About

Support added for static `MPLS` packet header in flows.

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.8.6](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.8.6/artifacts/openapi.yaml) |
| snappi                     | [0.8.8](https://pypi.org/project/snappi/0.8.8)                                                                                              |
| gosnappi                   | [0.8.8](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.8.8)                                                        |
| ixia-c-controller          | [0.0.1-3027](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                       |
| ixia-c-traffic-engine      | [1.4.1.29](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                                     |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                                 |
| ixia-c-protocol-engine     | 1.00.0.209                                                                                                                               |
| ixia-c-operator            | [0.1.94](https://hub.docker.com/r/ixiacom/ixia-c-operator/tags)                                                                             |
| ixia-c-gnmi-server         | [1.8.10](https://hub.docker.com/r/ixiacom/ixia-c-gnmi-server/tags)                                                                          |
| ixia-c-grpc-server         | [0.8.8](https://hub.docker.com/r/ixiacom/ixia-c-grpc-server/tags)                                                                           |
| ixia-c-one                 | [0.0.1-3027](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                         |

#### Release Features(s)

* Support added for static `MPLS` packet header in flows.
  - Fixed value is supported for all fields.
  - Dynamic `MPLS` is not supported yet.
    - `label` field's  default choice is `value` if it is selected as `auto`.

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release  v0.0.1-3002

> 27th July, 2022

#### About

This build contains stability fixes.

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.8.5](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.8.5/artifacts/openapi.yaml) |
| snappi                     | [0.8.5](https://pypi.org/project/snappi/0.8.5)                                                                                              |
| gosnappi                   | [0.8.5](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.8.5)                                                        |
| ixia-c-controller          | [0.0.1-3002](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                       |
| ixia-c-traffic-engine      | [1.4.1.29](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                                     |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                                 |
| ixia-c-protocol-engine     | 1.00.0.205                                                                                                                               |
| ixia-c-operator            | [0.1.94](https://hub.docker.com/r/ixiacom/ixia-c-operator/tags)                                                                             |
| ixia-c-gnmi-server         | [1.8.8](https://hub.docker.com/r/ixiacom/ixia-c-gnmi-server/tags)                                                                           |
| ixia-c-grpc-server         | [0.8.7](https://hub.docker.com/r/ixiacom/ixia-c-grpc-server/tags)                                                                           |
| ixia-c-one                 | [0.0.1-3002](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                         |

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release  v0.0.1-3000

> 21st July, 2022

#### About

This build contains stability fixes.

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.8.5](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.8.5/artifacts/openapi.yaml) |
| snappi                     | [0.8.5](https://pypi.org/project/snappi/0.8.5)                                                                                              |
| gosnappi                   | [0.8.5](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.8.5)                                                        |
| ixia-c-controller          | [0.0.1-3000](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                       |
| ixia-c-traffic-engine      | [1.4.1.29](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                                     |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                                 |
| ixia-c-protocol-engine     | 1.00.0.203                                                                                                                               |
| ixia-c-operator            | [0.1.94](https://hub.docker.com/r/ixiacom/ixia-c-operator/tags)                                                                             |
| ixia-c-gnmi-server         | [1.8.8](https://hub.docker.com/r/ixiacom/ixia-c-gnmi-server/tags)                                                                           |
| ixia-c-grpc-server         | [0.8.7](https://hub.docker.com/r/ixiacom/ixia-c-grpc-server/tags)                                                                           |
| ixia-c-one                 | [0.0.1-3000](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                         |

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release  v0.0.1-2994

> 1st July, 2022

#### About

This build contains stability fixes.

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.8.1](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.8.1/artifacts/openapi.yaml) |
| snappi                     | [0.8.2](https://pypi.org/project/snappi/0.8.2)                                                                                              |
| gosnappi                   | [0.8.2](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.8.2)                                                        |
| ixia-c-controller          | [0.0.1-2994](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                       |
| ixia-c-traffic-engine      | [1.4.1.29](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                                     |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                                 |
| ixia-c-protocol-engine     | 1.00.0.192                                                                                                                               |
| ixia-c-operator            | [0.1.94](https://hub.docker.com/r/ixiacom/ixia-c-operator/tags)                                                                             |
| ixia-c-gnmi-server         | [1.8.3](https://hub.docker.com/r/ixiacom/ixia-c-gnmi-server/tags)                                                                           |
| ixia-c-grpc-server         | [0.8.2](https://hub.docker.com/r/ixiacom/ixia-c-grpc-server/tags)                                                                           |
| ixia-c-one                 | [0.0.1-2994](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                         |

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release  v0.0.1-2992

> 30th June, 2022

#### About

This build contains stability fixes.

#### Build Details

| Component                  | Version                                                                                                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.8.1](https://redocly.github.io/redoc/?url=https://raw.githubusercontent.com/open-traffic-generator/models/v0.8.1/artifacts/openapi.yaml) |
| snappi                     | [0.8.2](https://pypi.org/project/snappi/0.8.2)                                                                                              |
| gosnappi                   | [0.8.2](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.8.2)                                                        |
| ixia-c-controller          | [0.0.1-2992](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                       |
| ixia-c-traffic-engine      | [1.4.1.29](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                                     |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                                 |
| ixia-c-protocol-engine     | 1.00.0.191                                                                                                                               |
| ixia-c-operator            | [0.1.94](https://hub.docker.com/r/ixiacom/ixia-c-operator/tags)                                                                             |
| ixia-c-gnmi-server         | [1.8.3](https://hub.docker.com/r/ixiacom/ixia-c-gnmi-server/tags)                                                                           |
| ixia-c-grpc-server         | [0.8.2](https://hub.docker.com/r/ixiacom/ixia-c-grpc-server/tags)                                                                           |
| ixia-c-one                 | [0.0.1-2992](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                         |

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release  v0.0.1-2969

> 16th June, 2022

#### About

This build contains stability fixes.

#### Build Details

| Component                  | Version                                                                                                                             |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.7.15](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.7.15/openapi.yaml) |
| snappi                     | [0.7.41](https://pypi.org/project/snappi/0.7.41)                                                                                       |
| gosnappi                   | [0.7.41](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.7.41)                                                 |
| ixia-c-controller          | [0.0.1-2969](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                  |
| ixia-c-traffic-engine      | [1.4.1.29](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                                |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                            |
| ixia-c-protocol-engine     | 1.00.0.181                                                                                                                          |
| ixia-c-operator            | [0.1.94](https://hub.docker.com/r/ixiacom/ixia-c-operator/tags)                                                                        |
| ixia-c-gnmi-server         | [1.7.31](https://hub.docker.com/r/ixiacom/ixia-c-gnmi-server/tags)                                                                     |
| ixia-c-grpc-server         | [0.7.17](https://hub.docker.com/r/ixiacom/ixia-c-grpc-server/tags)                                                                     |
| ixia-c-one                 | [0.0.1-2969](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                    |

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release  v0.0.1-2934

> 2nd June, 2022

#### About

This build contains bug fixes.

#### Build Details

| Component                  | Version                                                                                                                             |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.7.13](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.7.13/openapi.yaml) |
| snappi                     | [0.7.37](https://pypi.org/project/snappi/0.7.37)                                                                                       |
| gosnappi                   | [0.7.37](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.7.37)                                                 |
| ixia-c-controller          | [0.0.1-2934](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                  |
| ixia-c-traffic-engine      | [1.4.1.26](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                                |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                            |
| ixia-c-protocol-engine     | 1.00.0.174                                                                                                                          |
| ixia-c-operator            | [0.1.94](https://hub.docker.com/r/ixiacom/ixia-c-operator/tags)                                                                        |
| ixia-c-gnmi-server         | [1.7.27](https://hub.docker.com/r/ixiacom/ixia-c-gnmi-server/tags)                                                                     |
| ixia-c-grpc-server         | [0.7.15](https://hub.docker.com/r/ixiacom/ixia-c-grpc-server/tags)                                                                     |
| ixia-c-one                 | [0.0.1-2934](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                    |

#### Bug Fix(s)

* `ixia-c-controller` will return an empty response instead of error when `metrics` / `states` are queried right after boot-up.
* `ixia-c-gnmi-server` will return an empty response instead of error when `metrics` / `states` are queried without ever setting config

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release  v0.0.1-2897

> 19th May, 2022

#### Build Details

| Component                  | Version                                                                                                                           |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.7.8](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.7.8/openapi.yaml) |
| snappi                     | [0.7.18](https://pypi.org/project/snappi/0.7.18)                                                                                     |
| gosnappi                   | [0.7.18](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.7.18)                                               |
| ixia-c-controller          | [0.0.1-2897](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                |
| ixia-c-traffic-engine      | [1.4.1.26](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                              |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                          |
| ixia-c-protocol-engine     | 1.00.0.165                                                                                                                        |
| ixia-c-operator            | [0.1.94](https://hub.docker.com/r/ixiacom/ixia-c-operator/tags)                                                                      |
| ixia-c-gnmi-server         | [1.7.23](https://hub.docker.com/r/ixiacom/ixia-c-gnmi-server/tags)                                                                   |
| ixia-c-grpc-server         | [0.7.12](https://hub.docker.com/r/ixiacom/ixia-c-grpc-server/tags)                                                                   |
| ixia-c-one                 | [0.0.1-2897](https://github.com/orgs/open-traffic-generator/packages/container/package/ixia-c-one/)                                  |

#### New Feature(s)

* `ixia-c-one` is now supported on platforms with `cgroupv2` enabled. https://github.com/open-traffic-generator/ixia-c/issues/77

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release  v0.0.1-2801

> 9th May, 2022

#### About

This build includes stability fixes.

#### Build Details

| Component                  | Version                                                                                                                           |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.7.8](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.7.8/openapi.yaml) |
| snappi                     | [0.7.18](https://pypi.org/project/snappi/0.7.18)                                                                                     |
| gosnappi                   | [0.7.18](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.7.18)                                               |
| ixia-c-controller          | [0.0.1-2801](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                |
| ixia-c-traffic-engine      | [1.4.1.26](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                              |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                          |
| ixia-c-protocol-engine     | 1.00.0.158                                                                                                                        |
| ixia-c-operator            | [0.1.89](https://hub.docker.com/r/ixiacom/ixia-c-operator/tags)                                                                      |
| ixia-c-gnmi-server         | [1.7.15](https://hub.docker.com/r/ixiacom/ixia-c-gnmi-server/tags)                                                                   |
| ixia-c-grpc-server         | [0.7.8](https://hub.docker.com/r/ixiacom/ixia-c-grpc-server/tags)                                                                    |

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release  v0.0.1-2790

> 5th May, 2022

#### About

This build includes stability fixes.

#### Build Details

| Component                  | Version                                                                                                                           |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.7.8](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.7.8/openapi.yaml) |
| snappi                     | [0.7.18](https://pypi.org/project/snappi/0.7.18)                                                                                     |
| gosnappi                   | [0.7.18](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.7.18)                                               |
| ixia-c-controller          | [0.0.1-2790](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                |
| ixia-c-traffic-engine      | [1.4.1.26](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                              |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                          |
| ixia-c-protocol-engine     | 1.00.0.158                                                                                                                        |
| ixia-c-operator            | [0.0.80](https://hub.docker.com/r/ixiacom/ixia-c-operator/tags)                                                                      |
| ixia-c-gnmi-server         | [1.7.15](https://hub.docker.com/r/ixiacom/ixia-c-gnmi-server/tags)                                                                   |
| ixia-c-grpc-server         | [0.7.8](https://hub.docker.com/r/ixiacom/ixia-c-grpc-server/tags)                                                                    |

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release  v0.0.1-2770

> 21st April, 2022

#### About

This build includes stability fixes.

#### Build Details

| Component                  | Version                                                                                                                           |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.7.8](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.7.8/openapi.yaml) |
| snappi                     | [0.7.18](https://pypi.org/project/snappi/0.7.18)                                                                                     |
| gosnappi                   | [0.7.18](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.7.18)                                               |
| ixia-c-controller          | [0.0.1-2770](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                |
| ixia-c-traffic-engine      | [1.0.0.275](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                             |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                          |
| ixia-c-protocol-engine     | 1.00.0.154                                                                                                                        |
| ixia-c-operator            | [0.0.80](https://hub.docker.com/r/ixiacom/ixia-c-operator/tags)                                                                      |
| ixia-c-gnmi-server         | [1.7.13](https://hub.docker.com/r/ixiacom/ixia-c-gnmi-server/tags)                                                                   |
| ixia-c-grpc-server         | [0.7.8](https://hub.docker.com/r/ixiacom/ixia-c-grpc-server/tags)                                                                    |

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release  v0.0.1-2755

> 7th April, 2022

#### About

This build includes following bug fix

- Clearing of `port` and `flow` statistics as part of `set_config`.

#### Build Details

| Component                  | Version                                                                                                                           |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.7.8](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.7.8/openapi.yaml) |
| snappi                     | [0.7.18](https://pypi.org/project/snappi/0.7.18)                                                                                     |
| gosnappi                   | [0.7.18](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.7.18)                                               |
| ixia-c-controller          | [0.0.1-2755](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                |
| ixia-c-traffic-engine      | [1.4.1.23](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                              |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                          |
| ixia-c-protocol-engine     | 1.00.0.152                                                                                                                        |
| ixia-c-operator            | [0.0.75](https://hub.docker.com/r/ixiacom/ixia-c-operator/tags)                                                                      |
| ixia-c-gnmi-server         | [0.7.8](https://hub.docker.com/r/ixiacom/ixia-c-gnmi-server/tags)                                                                    |
| ixia-c-grpc-server         | [0.7.8](https://hub.docker.com/r/ixiacom/ixia-c-grpc-server/tags)                                                                    |

#### Bug Fix(s)

* Clearing of `port` and `flow` statistics is now part of `set_config`.

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release  v0.0.1-2738

> 25th March, 2022

#### About

This build includes following new functionalities

- fix in handling of `ether_type` field of ethernet packet

#### Build Details

| Component                  | Version                                                                                                                           |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.7.8](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.7.8/openapi.yaml) |
| snappi                     | [0.7.18](https://pypi.org/project/snappi/0.7.18)                                                                                     |
| gosnappi                   | [0.7.18](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.7.18)                                               |
| ixia-c-controller          | [0.0.1-2738](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                |
| ixia-c-traffic-engine      | [1.4.1.23](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                              |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                          |
| ixia-c-protocol-engine     | 1.00.0.151                                                                                                                        |
| ixia-c-operator            | [0.0.75](https://hub.docker.com/r/ixiacom/ixia-c-operator/tags)                                                                      |
| ixia-c-gnmi-server         | [0.7.8](https://hub.docker.com/r/ixiacom/ixia-c-gnmi-server/tags)                                                                    |
| ixia-c-grpc-server         | [0.7.8](https://hub.docker.com/r/ixiacom/ixia-c-grpc-server/tags)                                                                    |

#### New Feature(s)

* Users would be able to set `ether_type` in ethernet header which may not be based on the next header type.

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release  v0.0.1-2727

> 24th March, 2022

#### About

This build includes following new functionalities

- correct received(rx) rate statistics in port metrics
- auto destination mac learning support in destination mac field of ethernet packet

#### Build Details

| Component                  | Version                                                                                                                           |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.7.8](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.7.8/openapi.yaml) |
| snappi                     | [0.7.18](https://pypi.org/project/snappi/0.7.18)                                                                                     |
| gosnappi                   | [0.7.18](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.7.18)                                               |
| ixia-c-controller          | [0.0.1-2727](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                |
| ixia-c-traffic-engine      | [1.4.1.23](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                              |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                          |
| ixia-c-protocol-engine     | 1.00.0.151                                                                                                                        |
| ixia-c-operator            | [0.0.75](https://hub.docker.com/r/ixiacom/ixia-c-operator/tags)                                                                      |
| ixia-c-gnmi-server         | [0.7.8](https://hub.docker.com/r/ixiacom/ixia-c-gnmi-server/tags)                                                                    |
| ixia-c-grpc-server         | [0.7.8](https://hub.docker.com/r/ixiacom/ixia-c-grpc-server/tags)                                                                    |

#### New Feature(s)

* Correct received(rx) rate statistics support is incorporated as part of port metrics.

  * `frames_rx_rate`
  * `bytes_rx_rate`
* [Breaking Change] Auto learning of destination MAC is currently supported for both IPv4 and IPv6 Flows without any VLAN(originated from device endpoints) by setting ethernet destination with `choice` as `auto` in the packet. Earlier this was working by setting ethernet destination mac with "00:00:00:00:00:00" in the packet header.

  ```
      {
          "choice": "ethernet",
          "ethernet": {
              "dst": {
                  "choice": "auto"
              },
              "src": {
                  "choice": "value",
                  "value": "00:00:01:01:01:01"
              }
          }
      },
  ```

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release  v0.0.1-2678

> 11th March, 2022

#### About

This build contains stability and debuggability enhancements.

#### Build Details

| Component                  | Version                                                                                                                           |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.7.3](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.7.3/openapi.yaml) |
| snappi                     | [0.7.13](https://pypi.org/project/snappi/0.7.13)                                                                                     |
| gosnappi                   | [0.7.13](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.7.13)                                               |
| ixia-c-controller          | [0.0.1-2678](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                |
| ixia-c-traffic-engine      | [1.4.1.23](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                              |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                          |
| ixia-c-protocol-engine     | 1.00.0.146                                                                                                                        |
| ixia-c-operator            | [0.0.75](https://hub.docker.com/r/ixiacom/ixia-c-operator/tags)                                                                      |
| ixia-c-gnmi-server         | [0.7.5](https://hub.docker.com/r/ixiacom/ixia-c-gnmi-server/tags)                                                                    |
| ixia-c-grpc-server         | [0.7.7](https://hub.docker.com/r/ixiacom/ixia-c-grpc-server/tags)                                                                    |

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release  v0.0.1-2662

> 24th February, 2022

#### About

This build implements transmit(tx) statistics & transmit state of flow metrics.

#### Build Details

| Component                  | Version                                                                                                                           |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.7.3](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.7.3/openapi.yaml) |
| snappi                     | [0.7.13](https://pypi.org/project/snappi/0.7.13)                                                                                     |
| gosnappi                   | [0.7.13](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.7.13)                                               |
| ixia-c-controller          | [0.0.1-2662](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                |
| ixia-c-traffic-engine      | [1.4.1.23](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                              |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                          |
| ixia-c-protocol-engine     | 1.00.0.144                                                                                                                        |
| ixia-c-operator            | [0.0.75](https://hub.docker.com/r/ixiacom/ixia-c-operator/tags)                                                                      |
| ixia-c-gnmi-server         | [0.7.5](https://hub.docker.com/r/ixiacom/ixia-c-gnmi-server/tags)                                                                    |
| ixia-c-grpc-server         | [0.7.6](https://hub.docker.com/r/ixiacom/ixia-c-grpc-server/tags)                                                                    |

#### New Feature(s)

* Transmit(tx) statistics & Transmit state support is incorporated as part of flow metrics.
  * `transmit`
  * `frames_tx`
  * `frames_tx_rate`

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release v0.0.1-2610

> 10th February, 2022

#### About

This build contains stability fixes.

#### Build Details

| Component                  | Version                                                                                                                           |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.7.3](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.7.3/openapi.yaml) |
| snappi                     | [0.7.13](https://pypi.org/project/snappi/0.7.13)                                                                                     |
| gosnappi                   | [0.7.13](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.7.13)                                               |
| ixia-c-controller          | [0.0.1-2610](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                |
| ixia-c-traffic-engine      | [1.4.1.5](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                               |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                          |
| ixia-c-protocol-engine     | 1.00.0.133                                                                                                                        |
| ixia-c-operator            | [0.0.72](https://hub.docker.com/r/ixiacom/ixia-c-operator/tags)                                                                      |
| ixia-c-gnmi-server         | [0.7.5](https://hub.docker.com/r/ixiacom/ixia-c-gnmi-server/tags)                                                                    |
| ixia-c-grpc-server         | [0.7.5](https://hub.docker.com/r/ixiacom/ixia-c-grpc-server/tags)                                                                    |

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release v0.0.1-2597

> 27th January, 2022

#### About

This build contains debuggability enhancements.

#### Build Details

| Component                  | Version                                                                                                                           |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.7.2](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.7.2/openapi.yaml) |
| snappi                     | [0.7.6](https://pypi.org/project/snappi/0.7.6)                                                                                       |
| gosnappi                   | [0.7.6](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.7.6)                                                 |
| ixia-c-controller          | [0.0.1-2597](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                |
| ixia-c-traffic-engine      | [1.4.1.2](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                               |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                          |
| ixia-c-protocol-engine     | 1.00.0.133                                                                                                                        |
| ixia-c-operator            | [0.0.70](https://hub.docker.com/r/ixiacom/ixia-c-operator/tags)                                                                      |
| ixia-c-gnmi-server         | [0.7.4](https://hub.docker.com/r/ixiacom/ixia-c-gnmi-server/tags)                                                                    |
| ixia-c-grpc-server         | [0.7.4](https://hub.docker.com/r/ixiacom/ixia-c-grpc-server/tags)                                                                    |

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release v0.0.1-2543

> 16th December, 2021

#### About

This build contains stability fixes.

#### Build Details

| Component                  | Version                                                                                                                           |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.7.2](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.7.2/openapi.yaml) |
| snappi                     | [0.7.3](https://pypi.org/project/snappi/0.7.3)                                                                                       |
| gosnappi                   | [0.7.3](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.7.3)                                                 |
| ixia-c-controller          | [0.0.1-2543](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                |
| ixia-c-traffic-engine      | [1.4.1.2](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                               |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                          |
| ixia-c-protocol-engine     | 1.00.0.127                                                                                                                        |
| ixia-c-operator            | [0.0.70](https://hub.docker.com/r/ixiacom/ixia-c-operator/tags)                                                                      |
| ixia-c-gnmi-server         | [0.7.2](https://hub.docker.com/r/ixiacom/ixia-c-gnmi-server/tags)                                                                    |
| ixia-c-grpc-server         | [0.7.2](https://hub.docker.com/r/ixiacom/ixia-c-grpc-server/tags)                                                                    |

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release v0.0.1-2446

> 2nd December, 2021

#### About

This build introduces ability to return large `FramesTx/RX` values by `metric` APIs.

#### Build Details

| Component                  | Version                                                                                                                             |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.6.13](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.6.13/openapi.yaml) |
| snappi                     | [0.6.21](https://pypi.org/project/snappi/0.6.21)                                                                                       |
| gosnappi                   | [0.6.21](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.6.21)                                                 |
| ixia-c-controller          | [0.0.1-2446](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                  |
| ixia-c-traffic-engine      | [1.4.0.15](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                                |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                            |
| ixia-c-protocol-engine     | 1.00.0.115                                                                                                                          |
| ixia-c-operator            | [0.0.70](https://hub.docker.com/r/ixiacom/ixia-c-operator/tags)                                                                        |
| ixia-c-gnmi-server         | [0.6.18](https://hub.docker.com/r/ixiacom/ixia-c-gnmi-server/tags)                                                                     |
| ixia-c-grpc-server         | [0.6.17](https://hub.docker.com/r/ixiacom/ixia-c-grpc-server/tags)                                                                     |

#### New Feature(s)

* Maximum `FramesTx` and `FramesRx` value that can be correctly returned by `flow_metrics` and `port_metrics` has been increased from 2147483648 to 9.223372e+18

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release v0.0.1-2399

> 18th November, 2021

#### About

This build introduces ability to auto plug in default values for missing fields with primitive types upon receiving JSON payload.

#### Build Details

| Component                  | Version                                                                                                                             |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.6.10](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.6.10/openapi.yaml) |
| snappi                     | [0.6.16](https://pypi.org/project/snappi/0.6.16)                                                                                       |
| gosnappi                   | [0.6.16](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.6.16)                                                 |
| ixia-c-controller          | [0.0.1-2399](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                  |
| ixia-c-traffic-engine      | [1.4.0.15](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                                |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                            |
| ixia-c-protocol-engine     | 1.00.0.111                                                                                                                          |
| ixia-c-operator            | [0.0.70](https://hub.docker.com/r/ixiacom/ixia-c-operator/tags)                                                                        |
| ixia-c-gnmi-server         | [0.6.14](https://hub.docker.com/r/ixiacom/ixia-c-gnmi-server/tags)                                                                     |
| ixia-c-grpc-server         | [0.6.15](https://hub.docker.com/r/ixiacom/ixia-c-grpc-server/tags)                                                                     |

#### New Feature(s)

* Upon receiving JSON payload, ixia-c-controller will now automatically plug in default values for missing fields with primitive types.

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release v0.0.1-2367

> 5th November, 2021

#### About

This build introduces uniform logging across some Ixia-c components.

#### Build Details

| Component                  | Version                                                                                                                           |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.6.7](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.6.7/openapi.yaml) |
| snappi                     | [0.6.12](https://pypi.org/project/snappi/0.6.12)                                                                                     |
| gosnappi                   | [0.6.12](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.6.12)                                               |
| ixia-c-controller          | [0.0.1-2367](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                |
| ixia-c-traffic-engine      | [1.4.0.15](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                              |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                          |
| ixia-c-protocol-engine     | 1.00.0.96                                                                                                                         |
| ixia-c-operator            | 0.0.1-65                                                                                                                          |
| ixia-c-gnmi-server         | [0.6.11](https://hub.docker.com/r/otgservices/otg-gnmi-server/tags)                                                                  |
| ixia-c-grpc-server         | [0.6.11](https://hub.docker.com/r/otgservices/otg-grpc-server/tags)                                                                  |

#### Bug Fix(s)

* Introduced structured logging for `ixia-c-gnmi-server` and `ixia-c-grpc-server` to aid uniform logging across Ixia-c components.

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release v0.0.1-2342

> 27th October, 2021

#### About

This build contains validation bug fixes.

#### Build Details

| Component                  | Version                                                                                                                           |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.6.5](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.6.5/openapi.yaml) |
| snappi                     | [0.6.5](https://pypi.org/project/snappi/0.6.5)                                                                                       |
| gosnappi                   | [0.6.5](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.6.5)                                                 |
| ixia-c-controller          | [0.0.1-2342](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                |
| ixia-c-traffic-engine      | [1.4.0.15](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                              |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                          |
| ixia-c-protocol-engine     | 1.00.0.83                                                                                                                         |
| ixia-c-operator            | 0.0.1-65                                                                                                                          |
| ixia-c-gnmi-server         | [0.6.6](https://hub.docker.com/r/otgservices/otg-gnmi-server/tags)                                                                   |
| ixia-c-grpc-server         | [0.6.6](https://hub.docker.com/r/otgservices/otg-grpc-server/tags)                                                                   |

#### Bug Fix(s)

* Validation has been fixed for traffic configuration consisting of IPv4 and IPv6 interface names

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release v0.0.1-2337

> 21st October, 2021

#### About

This build contains bugfixes for SetConfig and FPS values in GetMetrics.

#### Build Details

| Component                  | Version                                                                                                                           |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.6.5](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.6.5/openapi.yaml) |
| snappi                     | [0.6.5](https://pypi.org/project/snappi/0.6.5)                                                                                       |
| gosnappi                   | [0.6.5](https://pkg.go.dev/github.com/open-traffic-generator/snappi/gosnappi@v0.6.5)                                                 |
| ixia-c-controller          | [0.0.1-2337](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                |
| ixia-c-traffic-engine      | [1.4.0.14](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                              |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                          |
| ixia-c-protocol-engine     | 1.00.0.83                                                                                                                         |
| ixia-c-operator            | 0.0.1-65                                                                                                                          |
| ixia-c-gnmi-server         | [0.6.6](https://hub.docker.com/r/otgservices/otg-gnmi-server/tags)                                                                   |
| ixia-c-grpc-server         | [0.6.6](https://hub.docker.com/r/otgservices/otg-grpc-server/tags)                                                                   |

#### New Feature(s)

* The race condition during connection initialization in `SetConfig` is fixed for scenarios involving large port count.
* FPS value in `GetMetrics` for ports and flows is fixed for scenarios involving multiple consecutive SetTransmitState calls.

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release v0.0.1-2289

> 29th September, 2021

#### About

This build contains support for performance optimisation through concurrent port operations.

#### Build Details

| Component                  | Version                                                                                                                           |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.6.1](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.6.1/openapi.yaml) |
| snappi                     | [0.6.1](https://pypi.org/project/snappi/0.6.1)                                                                                       |
| ixia-c-controller          | [0.0.1-2289](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                |
| ixia-c-traffic-engine      | [1.4.0.13](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                              |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                          |
| ixia-c-protocol-engine     | 1.00.0.70                                                                                                                         |
| otg-gnmi-server            | [0.6.1](https://hub.docker.com/r/otgservices/otg-gnmi-server/tags)                                                                   |
| otg-grpc-server            | [0.6.1](https://hub.docker.com/r/otgservices/otg-grpc-server/tags)                                                                   |

#### New Feature(s)

* Performance is optimised through concurrent port operations.

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release v0.0.1-2185

> 8th September, 2021

#### About

This build contains support for updating flow rate without disrupting transmit state.

#### Build Details

| Component                  | Version                                                                                                                           |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.5.4](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.5.4/openapi.yaml) |
| snappi                     | [0.5.3](https://pypi.org/project/snappi/0.5.3)                                                                                       |
| ixia-c-controller          | [0.0.1-2185](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                |
| ixia-c-traffic-engine      | [1.4.0.11](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                              |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                          |
| ixia-c-protocol-engine     | 1.00.0.56                                                                                                                         |
| otg-gnmi-server            | [0.5.2](https://hub.docker.com/r/otgservices/otg-gnmi-server/tags)                                                                   |
| otg-grpc-server            | [0.5.3](https://hub.docker.com/r/otgservices/otg-grpc-server/tags)                                                                   |

#### New Feature(s)

* Updating flow rate without disrupting transmit state is now supported. Rate of multiple flows can be updated simultaneously through `update_flows` api without stopping the traffic.

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release v0.0.1-2120

> 27th August, 2021

#### About

This build contains support for capture filter, setting GRE checksum flag, redirecting Ixia-c controller log to stdout and some bug fixes.

#### Build Details

| Component                  | Version                                                                                                                             |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.4.12](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.4.12/openapi.yaml) |
| snappi                     | [0.4.25](https://pypi.org/project/snappi/0.4.25)                                                                                       |
| ixia-c-controller          | [0.0.1-2120](https://hub.docker.com/r/ixiacom/ixia-c-controller/tags)                                                                  |
| ixia-c-traffic-engine      | [1.4.0.9](https://hub.docker.com/r/ixiacom/ixia-c-traffic-engine/tags)                                                                 |
| ixia-c-app-usage-reporter  | [0.0.1-37](https://hub.docker.com/r/ixiacom/ixia-c-app-usage-reporter/tags)                                                            |
| ixia-c-protocol-engine     | 1.00.0.50                                                                                                                           |
| otg-gnmi-server            | [0.4.4](https://hub.docker.com/r/otgservices/otg-gnmi-server/tags)                                                                     |
| otg-grpc-server            | [0.0.9](https://hub.docker.com/r/otgservices/otg-grpc-server/tags)                                                                     |

#### New Feature(s)

* Capture filters are now supported. Multiple patterns can be specified in the configuration.
* Controller log is now redirected to stdout. `docker logs` can now be used to access Ixia-c controller logs.
* Checksum field in `GRE` header now can be set.

#### Bug Fixes

* All patterns of IPv6 value now can be set for `increment` and `decrement` properties in flow header fields.
* Default value of step for `decrement` properties in flow header fields is now set correctly.

#### Known Issues

* The metric `loss` in flow metrics is currently not supported.

## Release v0.0.1-1622

> 25th June, 2021

#### About

This build contains support for protocols GRE and VXLAN (RFC 2784), enabling/disabling flow metrics and some bug fixes.

#### Build Details

| Component                  | Version                                                                                                                           |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.4.0](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.4.0/openapi.yaml) |
| snappi                     | 0.4.0                                                                                                                             |
| ixia-c-controller          | 0.0.1-1622                                                                                                                        |
| ixia-c-traffic-engine      | 1.4.0.1                                                                                                                           |
| ixia-c-app-usage-reporter  | 0.0.1-36                                                                                                                          |

#### New Feature(s)

* Flow header configuration for protocols `GRE` and `VXLAN (RFC 2784)` are now supported.
* Flow metrics is now disabled by default to allow transmitting packets with `unaltered payload `(i.e. without any timestamps and instrumentation bytes embedded in it).
* Flow metrics (including metrics that are its sub-properties, e.g. `latency` and `timestamp`) can now be explicitly enabled on per-flow basis.

#### Bug Fixes

* `ixia-c-controller` can now safely serve multiple parallel requests from different clients preventing any undefined behavior.
* Port metrics can now be fetched for ports which are not part of flow configuration.
* Providing port locations for `ixia-c-traffic-engine` running in unsupported mode will now throw a user-friendly error.
* Default values for `increment` and `decrement` properties in flow header fields are now aligned per Open Traffic Generator API.

#### Known Issues

* Checksum field in `GRE` header currently cannot be set.
* The metric `loss` in flow metrics is currently not supported.

## Release v0.0.1-1388

> 31st May, 2021

#### About

This build contains support for flow delay and some bug fixes.

#### Build Details

| Component                  | Version                                                                                                                             |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Open Traffic Generator API | [0.3.10](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.3.10/openapi.yaml) |
| snappi                     | 0.3.20                                                                                                                              |
| ixia-c-controller          | 0.0.1-1388                                                                                                                          |
| ixia-c-traffic-engine      | 1.2.0.12                                                                                                                            |
| ixia-c-app-usage-reporter  | 0.0.1-36                                                                                                                            |

#### New Feature(s)

* Ixia-c now supports `delay` parameter in flow configuration.  Refer to [v0.3.10](https://redocly.github.io/redoc/?url=https://github.com/open-traffic-generator/models/releases/download/v0.3.10/openapi.yaml) of the Open Traffic Generator API specification for more details.

#### Bug Fixes

* The flow configuration parameter `inter_burst_gap` when specified in nanoseconds can now be set to a value larger than 4.2 seconds.
* Invalid values can now be set for the `phb` (per hob behavior) field in the DSCP bits in the IPv4 header.
* The `set_config` method will return an error when flows are over subscribed.
* Fixed an error in calculation for packet counts when `duration` is set in terms of fixed_seconds.

#### Known Issues

* The metrics `frames_rx_rate` and `bytes_rx_rate` in port statistics are not calculated correctly and are always zero.
* The metric `min_latency_ns` in flow statistics is not calculated correctly and is always zero.
