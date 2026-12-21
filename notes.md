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