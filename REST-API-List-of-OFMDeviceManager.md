### OFMDeviceManager REST API list

#### get all device list

API: `/wm/device/all/json`

Result:
```
[
  {
    entityClass: "DefaultEntityClass",
    mac: [
      "16:ab:82:62:a4:71"
    ],
    ipv4: [
      "10.0.0.1"
    ],
    vlan: [ ],
    attachmentPoint: [
      {
        port: 1,
        switchDPID: "00:00:00:00:00:00:00:0b",
        errorStatus: null
      }
    ],
    lastSeen: 1395128045417
  },
  {
    entityClass: "DefaultEntityClass",
    mac: [
      "82:79:61:6f:5c:ad"
    ],
    ipv4: [
      "10.0.0.2"
    ],
    vlan: [ ],
    attachmentPoint: [
      {
        port: 1,
        switchDPID: "00:00:00:00:00:00:00:15",
        errorStatus: null
      }
    ],
    lastSeen: 1395128045415
  }
]
```
