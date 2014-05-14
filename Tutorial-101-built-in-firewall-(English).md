### Prerequisite

To use firewall, you must use `BasicOFController`. We will assume that the OpenIRIS system is running on 127.0.0.1. To use Firewall REST API, we have used `curl`. 

### Support of database
Firewall supports the persistent database but you can use this without DB.
Firewall starts with DB if you have set DB properly, and starts without DB otherwise. 
In other words, you don't need to consider the selection of DB support because it checks DB connection when object created and determines DB support automatically.


### Build a network topology (linear)

After running OpenIRIS, let's create a linear network topology.
```
sudo mn --controller=remote,127.0.0.1 --topo=linear,3
```

This will create a network topology shown below:
```
+---+        +----+       +----+       +----+      +----+
|h1 |+------+|  s |+-----+|  s |+-----+|  s |+----+|h3  |
+---+        +----+       +----+       +----+      +----+
                             +
                             |
                             +
                          +----+
                          | h2 |
                          +----+
```

At this moment, `pingall` might succeed for each pair of hosts. After checking it, let's enable the firewall module by the following command.

### Enabling Firewall

Just open a new terminal other than the Mininet CLI console. Then, input the following command. (curl is not a Mininet command)
```
curl http://127.0.0.1:8080/wm/firewall/module/enable/json
```
After that, pingall will fail for all pairs of hosts. Please don't panic, because it's normal. 

### Allow a specific set of flows 

Then, let's enable ARP and ICMP packets between 10.0.0.1 (h1) and 10.0.0.3 (h3). 
```
curl -X POST -d '{"src-ip":"10.0.0.1/32", "dst-ip":"10.0.0.3/32", "dl-type":"ARP" }' http://127.0.0.1:8080/wm/firewall/rules/json
curl -X POST -d '{"src-ip":"10.0.0.3/32", "dst-ip":"10.0.0.1/32", "dl-type":"ARP" }' http://127.0.0.1:8080/wm/firewall/rules/json
curl -X POST -d '{"src-ip":"10.0.0.1/32", "dst-ip":"10.0.0.3/32", "nw-proto":"ICMP" }' http://127.0.0.1:8080/wm/firewall/rules/json
curl -X POST -d '{"dst-ip":"10.0.0.3/32", "dst-ip":"10.0.0.1/32", "nw-proto":"ICMP" }' http://127.0.0.1:8080/wm/firewall/rules/json
```

OK. Now, let's do the following command in the Mininet console. 
```
h1 ping h3
```

Then, you will see the Ping succeeds. They indicates the Firewall module successfully applied a set of flow rules to allow a set of network flows. 

### List all Firewall rules

You can list all Firewall rules by the following command.
```
curl http://127.0.0.1:8080/wm/firewall/rules/json
```

### Deleting Firewall rules

You can remove a specific Firewall rule by the following command. You must specify the rule ID. You can check rule ID by listing all firewall rules. (See above)
```
curl -X DELETE -d ‘{“ruleid”:”1234567890”}' http://127.0.0.1:8080/wm/firewall/rules/json
```

To remove all rules at one, you can use the following command:
```
curl -X DELETE -d '' http://127.0.0.1:8080/wm/firewall/rules/json
```

### Disable Firewall module

You can disable firewall with the following REST API call. 
```
curl http://127.0.0.1:8080/wm/firewall/module/disable/json
```