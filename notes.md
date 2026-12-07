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