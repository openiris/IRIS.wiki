### OFMStaticFlowEntryManager API list

### retrieve

#### retrieve all static flow entries

API: `/wm/staticflowentry/list/all/json`

Result:
```
{
	"drop":"
		{
			switch=00:00:00:00:00:00:00:01,
			name=drop,
			priority=11,
			active=true,
			actions=[]
		}",
	"s3":"
		{
			switch=00:00:00:00:00:00:00:01,
			name=s3,
			priority=100,
			eth_type=0x0806,
			ipv4_src=10.0.0.1,
			ipv4_dst=10.0.0.2,
			active=true,
			actions=
				[
					{output=2}
				]
		}",
	"s4":"
		{
			switch=00:00:00:00:00:00:00:01,
			name=s4,
			priority=100,
			eth_type=0x0806,
			ipv4_src=10.0.0.2,
			ipv4_dst=10.0.0.1,
			active=true,
			actions=
				[
					{output=1}
				]
		}"
}
```

#### retrieve static flow entries of the specific switch

API: `/wm/staticflowentry/list/{switch}/json`

Result:
```
{
	"s1":"
		{
			switch=00:00:00:00:00:00:00:01,
			name=s1,
			priority=101,
			eth_type=0x0800,
			ipv4_src=10.0.0.1,
			ipv4_dst=10.0.0.2,
			active=true,
			instructions=
				[
					{
						apply_actions=
							[
								{output=2}
							]
					}
				]
		}",
	"drop":"
		{
			switch=00:00:00:00:00:00:00:01,
			name=drop,
			priority=11,
			active=true
		}",
	"s3":"
		{
			switch=00:00:00:00:00:00:00:01,
			name=s3,
			priority=101,
			eth_type=0x0806,
			ipv4_src=10.0.0.1,
			ipv4_dst=10.0.0.2,
			active=true,
			instructions=
				[
					{
						apply_actions=
							[
								{output=2}
							]
					}
				]
		}"
}
```

### clear

#### clear all static flow entries

API: `/wm/staticflowentry/clear/all/json`

Result:
```
{"result":"All entries are cleared."}
```

#### clear static flow entries of the specific switch

API: `/wm/staticflowentry/clear/{switch}/json`

Result:
```
{"result":"All entries are cleared."}
```

### add and delete

API: `/wm/staticflowentry/json`

#### add static flow entry

example for OF1.0: `curl -d '{"switch":"00:00:00:00:00:00:00:01","name":"s2","priority":"100","eth_type":"0x0800","ipv4_src":"10.0.0.2","ipv4_dst":"10.0.0.1","active":"true","actions":[{"output":"1"}]}' http://{controller}:8080/wm/staticflowentry/json`

example for OF1.3: `curl -d '{"switch":"00:00:00:00:00:00:00:01","name":"s2","priority":"101","eth_type":"0x0800","ipv4_src":"10.0.0.2","ipv4_dst":"10.0.0.1","active":"true","instructions":[{"apply_actions":[{"output":"1"}]}]}' http://{controller}:8080/wm/staticflowentry/json`

Result:
```
{"result":"Entry pushed: s1"}
```

#### delete static flow entry

example: `curl -X DELETE -d '{"name":"s1"}' http://{controller}:8080/wm/staticflowentry/json`

Result:
```
{"result":"Entry deleted: s1"}
```
