**Device Tab**

Device
* Site
* Device Type
* Serial Number (recommended, not required)

Management
* Status
* Role: Core

Custom Fields
* ASN (underlay)
* Building Code

**Interfaces Tab**

lo0.0 with IP address for route reflector
For each active interface
* Name
* Enabled
* Type
* IP Address
* Connection to EVPN device

Each connected device must have a status of 'Active' or the BGP session will not be created.

**Config Context**
* mgmt IP for OOB access
