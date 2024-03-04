The templates that are included are primarily built to support a campus network running on a Juniper-based EVPN network.  EVPN encapsulates traffic and distributes this information via BGP.  The EVPN information includes both MAC addresses and IP addresses, much like ARP, so any EVPN endpoint can find out how to tunnel traffic to other devices.  EVPN is also be used to create LAGs that are split across multiple systems (ESI LAGs).

**Core**

The core routers connect the devices in the underlay network for EVPN and run the BGP route reflectors that are used for the EVPN overlay network.  The only systems on the underlay network are the systems that participate in the EVPN overlay network, which is the distribution routers and the service nodes.  The underlay network does not have to be BGP, but it is currently configured that way in the templates.

**Distribution**

The distribution routers are the main EVPN systems on the network.  The distribution routers provide the main uplinks for all of the access layer devices.  The VLANs present on the distribution routers is dynamically determined based on the connected devices.  Any regular networks that are routed on the Juniper network will have an anycast IRB interface dynamically created for each VLAN on the device, which serves as the default gateway for that network.

**Service Nodes**

The service nodes are EVPN systems like the distribution routers, but are generally used to interconnect VRFs or administrative domains, whether that be through firewalls (the default), or BGP or another routing protocol to a separate network.  The service nodes will contain all VRFs that are not isolated.

**WAN Routers**

The WAN routers connect directly to the service nodes.  This lets traffic bypass the stateful firewalls if that is required for performance reasons.

**Access**

Access devices generally connect to 2 distribution routers via an ESI LAG and pass only layer 2 traffic.