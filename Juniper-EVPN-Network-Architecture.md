The templates that are included are primarily built to support a campus network running a Juniper-based EVPN network.

Core

The core routers connect the devices in the underlay network for EVPN and run the BGP route reflectors that are used for the EVPN overlay network.  The only systems on the underlay network are the systems that participate in the EVPN overlay network, which is the distribution routers and the service nodes.  The underlay network does not have to be BGP, but it is currently configured that way in the templates.

Distribution

The distribution routers are the main EVPN systems on the network.  The distribution routers

Service Nodes

WAN

Access

