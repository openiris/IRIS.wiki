This document shows the list of OpenIRIS REST APIs for the current release. 

### OFMStateManager 

#### retrieve all switches

API: `/wm/core/controller/switches/json`

Result:
```
[
  {
    dpid: "00:00:00:00:00:00:00:02",
    inetAddress: "/129.254.72.127:36176",
    connectedSince: 1395125577218
  },
  {
    dpid: "00:00:00:00:00:00:00:01",
    inetAddress: "/129.254.72.127:36175",
    connectedSince: 1395125577159
  },
  {
    dpid: "00:00:00:00:00:00:00:15",
    inetAddress: "/129.254.72.127:36179",
    connectedSince: 1395125577463
  },
  {
    dpid: "00:00:00:00:00:00:00:03",
    inetAddress: "/129.254.72.127:36177",
    connectedSince: 1395125577280
  },
  {
    dpid: "00:00:00:00:00:00:00:0b",
    inetAddress: "/129.254.72.127:36178",
    connectedSince: 1395125577369
  }
]
```

#### Switch aggregate flow statistics

API: `/wm/core/switch/{switchid}/aggregate/json`

Result:
```
{
  00:00:00:00:00:00:00:15: [
    {
      xid: 12689,
      flags: [ ],
      packetCount: 693,
      byteCount: 67914,
      flowCount: 2,
      type: "STATS_REPLY",
      version: "OF_10",
      statsType: "AGGREGATE"
    }
  ]
}
```

