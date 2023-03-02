 See [this MediaSpace video](https://mediaspace.illinois.edu/media/t/1_zrofysyf) for the source material.

Facilities & Services Building codes designate campus networks.
See [here](https://fs.illinois.edu/about-us/building-list-by-building-number) for a list.

For Siebel CS, it is 0563.

As an exception, if the network starts with uiuc, then it is generally one hop closer to the core switches (see the ITPF video below), and is almost certainly building agnostic.

From the Introduction to UIUC Networks presentation: at around the ~24 minute mark, Chris Skaar has access to 0563-edge-net, 0563-apn-net, 0563-siebeldcedge-net.

Chris Skaar also has access to a service called "Akamai Cluster"

Aruba 5406R -> These are the model of the "Core Switches"
Aruba 3810 -> These are the newer less powerful routers

The port information in IRIS is populated by SNMP
