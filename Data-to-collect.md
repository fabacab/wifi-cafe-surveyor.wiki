What data do we want to know?

> :question: This is a rough draft of a data schema; foreign keys and other relationships are not yet defined but should be somewhat self-evident from the sketch.

# Venue

Information about a specific location where a network (security) device exists, i.e., a Wi-Fi hotspot.

* Venue name (e.g., "Starbucks" or "Joe's Coffee Shop")
* Owner (e.g., "Starbucks, Inc." or "Joe Smith")
* Address
* Latitude/longitude
* …?

# Owners

Information about a venue owner.

* Type of entity (enum)
 * Multinational corporation
 * Small company
 * Individual proprietor (LLC, etc.)
* …?

# Networks

Information about a specific network. (A venue may have more than one network.)

* Network name (SSID?)
* IP range
* DHCP pool
* VLAN configuration
* MAC address filtering?
* Devices (see [devices](#devices))
* …?

# Devices

Information about devices attached to a specific network.

* MAC address
* IP address (e.g., "default gateway" if the device is the AP base station)
* Network name (SSID)
* Vendor name (e.g., "Cisco" or "Dell")
* Device family (e.g., "SonicWALL")
* Device serial number (if we can get it…?)
* …?