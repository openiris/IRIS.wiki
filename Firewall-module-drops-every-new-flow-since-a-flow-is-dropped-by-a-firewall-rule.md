The old implementation of firewall and forwarding module has a problem that once a new flow is dropped by a firewall rule, every new flow is also dropped. We found out that this problem is caused by a flow record which has no match fields, and is configured to drop everything. 

However, this problem can be easily fixed with a simple patch on Forwarding.java. Let's look at the source code of the *doDropFlow* method. The beginning of the method is as follows:

#+BEGIN_EXAMPLE
OFMatch match = new OFMatch();
match.loadFromPacket(pi.getPacketData(), pi.getInPort());
if (decision.getWildcards() != null) {
    match.setWildcards(decision.getWildcards());
}
#+END_EXAMPLE

If a decision is made by a firewall to drop the flow, you can easily see that the wildcard of the match is replaced by the decision's wildcard. As the drop decision has a wildcard of 0x3fffff, that make every match field to be wildcarded. That is, that makes every match field as a not-to-care field. 

So the simple fix is to remove the following lines.

#+BEGIN_EXAMPLE
if (decision.getWildcards() != null) {
    match.setWildcards(decision.getWildcards());
}
#+END_EXAMPLE
