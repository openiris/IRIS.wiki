### OFMFirewall API list

### Controll or retrieve firewall

#### enable firewall

API: `/wm/firewall/module/enable/json`

Result:
```
{"status" : "success", "details" : "firewall running"}
```

#### disable firewall

API: `/wm/firewall/module/disable/json`

Result:
```
{"status" : "success", "details" : "firewall stopped"}
```

#### inquiry firewall status

API: `/wm/firewall/module/status/json`

Result:
```
{"result" : "firewall enabled"}
```

#### list all firewall rules

API: `/wm/firewall/module/storagerules/json`

Result:
```
[
	{
		"wildcard_nw_dst":"false",
		"wildcard_dl_type":"false",
		"tp_src":"0",
		"in_port":"0",
		"wildcard_in_port":"true",
		"wildcard_dl_src":"true",
		"dl_type":"2048",
		"nw_dst_prefix":"167772163",
		"nw_dst_maskbits":"32",
		"nw_proto":"1",
		"wildcard_tp_dst":"true",
		"dl_dst":"0",
		"wildcard_nw_src":"false",
		"tp_dst":"0",
		"wildcard_nw_proto":"false",
		"wildcard_dpid":"true",
		"priority":"0",
		"action":"1",
		"dpid":"-1",
		"dl_src":"0",
		"wildcard_dl_dst":"true",
		"ruleid":"1076469027",
		"nw_src_prefix":"167772161",
		"nw_src_maskbits":"32",
		"wildcard_tp_src":"true"
	},
	...
	{
		"wildcard_nw_dst":"false",
		"wildcard_dl_type":"false",
		"tp_src":"0",
		"in_port":"0",
		"wildcard_in_port":"true",
		"wildcard_dl_src":"true",
		"dl_type":"2048",
		"nw_dst_prefix":"167772161",
		"nw_dst_maskbits":"32",
		"nw_proto":"1",
		"wildcard_tp_dst":"true",
		"dl_dst":"0",
		"wildcard_nw_src":"true",
		"tp_dst":"0",
		"wildcard_nw_proto":"false",
		"wildcard_dpid":"true",
		"priority":"0",
		"action":"1",
		"dpid":"-1",
		"dl_src":"0",
		"wildcard_dl_dst":"true",
		"ruleid":"210591514",
		"nw_src_prefix":"0",
		"nw_src_maskbits":"0",
		"wildcard_tp_src":"true"
	}
]
```

#### get subnet-mask

API: `/wm/firewall/module/get-subnet-mask/json`

Result:
```
{"subnet-mask" : "255.255.255.0"}
```

#### set subnet-mask

API: `/wm/firewall/module/set-subnet-mask/json`

Example: `curl -X POST -d '{"subnet-mask":"255.255.0.0"}' http://{controller}:8080/wm/firewall/rules/json`

Result:
```
{"status" : "success", "details" : "subnet-mask is set"}
```

### retrieve, insert and delete firewall rule

API: `/wm/firewall/rules/json`

#### retrieve firewall rules

Example: `curl http://{controller}:8080/wm/firewall/rules/json`

Result:
```
[
	{
		"ruleid":210591514,
		"dpid":-1,
		"in_port":0,
		"dl_src":0,
		"dl_dst":0,
		"dl_type":2048,
		"nw_src_prefix":0,
		"nw_src_maskbits":0,
		"nw_dst_prefix":167772161,
		"nw_dst_maskbits":32,
		"nw_proto":1,
		"tp_src":0,
		"tp_dst":0,
		"wildcard_dpid":true,
		"wildcard_in_port":true,
		"wildcard_dl_src":true,
		"wildcard_dl_dst":true,
		"wildcard_dl_type":false,
		"wildcard_nw_src":true,
		"wildcard_nw_dst":false,
		"wildcard_nw_proto":false,
		"wildcard_tp_src":true,
		"wildcard_tp_dst":true,
		"priority":0,
		"action":"ALLOW"
	},
	...
	{"ruleid":1076469027,"dpid":-1,"in_port":0,"dl_src":0,"dl_dst":0,"dl_type":2048,"nw_src_prefix":167772161,"nw_src_maskbits":32,"nw_dst_prefix":167772163,"nw_dst_maskbits":32,"nw_proto":1,"tp_src":0,"tp_dst":0,"wildcard_dpid":true,"wildcard_in_port":true,"wildcard_dl_src":true,"wildcard_dl_dst":true,"wildcard_dl_type":false,"wildcard_nw_src":false,"wildcard_nw_dst":false,"wildcard_nw_proto":false,"wildcard_tp_src":true,"wildcard_tp_dst":true,"priority":0,"action":"ALLOW"},{"ruleid":1278910780,"dpid":-1,"in_port":0,"dl_src":0,"dl_dst":0,"dl_type":2054,"nw_src_prefix":167772163,"nw_src_maskbits":32,"nw_dst_prefix":167772161,"nw_dst_maskbits":32,"nw_proto":0,"tp_src":0,"tp_dst":0,"wildcard_dpid":true,"wildcard_in_port":true,"wildcard_dl_src":true,"wildcard_dl_dst":true,"wildcard_dl_type":false,"wildcard_nw_src":false,"wildcard_nw_dst":false,"wildcard_nw_proto":true,"wildcard_tp_src":true,"wildcard_tp_dst":true,"priority":0,"action":"ALLOW"},
	{
		"ruleid":1646036006,
		"dpid":-1,
		"in_port":0,
		"dl_src":0,
		"dl_dst":0,
		"dl_type":2054,
		"nw_src_prefix":167772161,
		"nw_src_maskbits":32,
		"nw_dst_prefix":167772163,
		"nw_dst_maskbits":32,
		"nw_proto":0,
		"tp_src":0,
		"tp_dst":0,
		"wildcard_dpid":true,
		"wildcard_in_port":true,
		"wildcard_dl_src":true,
		"wildcard_dl_dst":true,
		"wildcard_dl_type":false,
		"wildcard_nw_src":false,
		"wildcard_nw_dst":false,
		"wildcard_nw_proto":true,
		"wildcard_tp_src":true,
		"wildcard_tp_dst":true,
		"priority":0,
		"action":"ALLOW"
	}
]
```

#### insert firewall rule

Example: `curl -X POST -d '{"src-ip":"10.0.0.1/32", "dst-ip":"10.0.0.3/32", "dl-type":"ARP" }' http://{controller}:8080/wm/firewall/rules/json`

Result:
```
{"status" : "Rule added"}
```

#### delete firewall rule by ruleid

Example: `curl -X DELETE -d '{"ruleid":"{ruleid}"}' http://{controller}:8080/wm/firewall/rules/json`

Example: `curl http://{controller}:8080/wm/firewall/rules/delete/{ruleid}/json`

Result:
```
{"status" : "Rule deleted"}
```

#### clear all firewall rules

Example: `curl -X DELETE -d '' http://{controller}:8080/wm/firewall/rules/json`

Result:
```
{"status" : "All rules are deleted."}
```
