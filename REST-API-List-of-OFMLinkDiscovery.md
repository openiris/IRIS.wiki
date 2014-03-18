### OFMLinkDiscovery API list

#### Retrieve all Link information

API: `/wm/topology/links/json`

Result: 
```
[
  {
    type: "internal",
    src-switch: "00:00:00:00:00:00:00:03",
    src-port: 1,
    src-port-state: [
      "STP_LISTEN"
    ],
    dst-switch: "00:00:00:00:00:00:00:02",
    dst-port: 2,
    dst-port-state: [
      "STP_LISTEN"
    ]
  },
  ...
  {
    type: "internal",
    src-switch: "00:00:00:00:00:00:00:03",
    src-port: 2,
    src-port-state: [
      "STP_LISTEN"
    ],
    dst-switch: "00:00:00:00:00:00:00:15",
    dst-port: 4,
    dst-port-state: [
      "STP_LISTEN"
    ]
  }
]
```