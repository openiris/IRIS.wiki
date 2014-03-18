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

#### Retrieve Switch Description

API: `/wm/core/switch/{switchid}/desc/json`

Result: 
```
{
  00:00:00:00:00:00:00:15: [
    {
      datapathDescription: "None",
      hardwareDescription: "Open vSwitch",
      manufacturerDescription: "Nicira Networks, Inc.",
      serialNumber: "None",
      softwareDescription: "1.4.0+build0"
    }
  ]
}
```

### Retrieve switch port list

API: `/wm/core/switch/{switchid}/port/json`

Result:
```
{
  00:00:00:00:00:00:00:15: [
    {
      portNumber: 3,
      transmitBytes: 80719,
      receiveBytes: 95675,
      transmitPackets: 1025,
      receivePackets: 1164,
      transmitDropped: 0,
      receiveDropped: 2,
      transmitErrors: 0,
      receiveErrors: 0,
      receiveFrameErrors: 0,
      receiveOverErrors: 0,
      receiveCrcErros: 0,
      collisions: 0
    },
    ...
    {
      portNumber: 2,
      transmitBytes: 188239,
      receiveBytes: 185020,
      transmitPackets: 2202,
      receivePackets: 2127,
      transmitDropped: 0,
      receiveDropped: 2,
      transmitErrors: 0,
      receiveErrors: 0,
      receiveFrameErrors: 0,
      receiveOverErrors: 0,
      receiveCrcErros: 0,
      collisions: 0
    }
  ]
}
```
