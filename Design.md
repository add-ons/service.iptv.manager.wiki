## Requirements
The IPTV Manager design is based on the following requirements:

**Mandatory:**
- The add-on should not require a service to subscribe to IPTV Manager
- The interface that add-ons must use should be simple and clean
- Add-ons may subscribe to VOD services and do not necessarily use XMLTV content internally
- We need to support add-ons using path-based (/iptv/channels) as well as query strings (?iptv=channels) routing
- Do not write information to SD cards

**Nice to have:**
- Add-ons with static streaming URLs could drop channels in a file and be done with it (poor man's integration)

## Inter-addon communication
One problem in Kodi currently is communication between a service and an add-on that may not have a running service.

### RunScript
One option is to call an add-on by an exposed script.

Unfortunately this interface does not allow for returning information to the requester. So this is only useful to initiate something, but is no message-passing mechanism.

Arguments can be provided with this call but are limited to `sys.argv` data limits and may require serialization for sending python datastructures.

**Usable for service → add-on communication**

### RunPlugin
Typically add-ons are being called through the RunPlugin interface which accepts a plugin://-type URL.

Unfortunately this interface does not allow for returning information to the requester. So this is only useful to initiate something, but is no message-passing mechanism.

Arguments can be provided with this call but are limited to `sys.argv` data limits and may require serialization for sending python datastructures.

**Usable for service → add-on communication**

### JSON-RPC
Unlike RunScript and RunAddon, JSON-RPC is a mechanism that supports returning information to the requester. Unfortunately, JSON-RPC requires the receiver to have a service running, and therefore is not a suitable candidate for calling an add-on as it would require add-ons to have a service running. We do not want to impose this complexity on add-on developers.

JSON-RPC could be a mechanism for an add-on to return information to the IPTV Manager service.

**Usable for add-on → service communication**

### Named pipes
If we have a mechanism to tell the add-on to subscribe to a named pipe, we could have the add-on send information over a named pipe back to the IPTV Service.

The advantages of named pipes are that they do not require disk-based access and have no imposed data limit, which are important features.

The downside is that they only work on Unix, so this is not acceptable as a solution.

### File-based communication
Another option we have is to write data to a **tmpfs** based file-system. We need to avoid doing writes to an SD card, and most (if not all) systems with SD cards make use of **tmpfs** for `/tmp` which makes the a possible candidate.

There is no data limit and service can communicate the location via another mechanism.

**Usable for add-on → service communication**

### HTTP-based communication
Another option is that the IPTV Manager starts an HTTP-webserver in order for add-ons to communicate data back.

There is no data limit and the service can communicate the location via another mechanism. The only concern we have that it complicates the service with another mechanism that should not be needed for inter-addon communication.

**Usable for add-on → service communication**


## Possible solutions for inter-addon communication

### Communication from service to add-on
- RunPlugin *-- preferred*
- RunScript

### Communication back from add-on to service
- File-based *-- preferred, but may violate kodidev rules for Kodi add-ons*
- HTTP-based


## Data formats

### Channels
This information that needs to be exchanged is pretty limited.

#### JSON (custom) *-- preferred*
- Easy for add-ons to integrate in Python
- Extensible

#### M3U *-- supported*
- Known standard
- Used by iptvsimple natively
- Requires parsing in IPTV Manager

### EPG
#### JSON (custom)
- Easy for add-ons to integrate in Python
- Extensible

#### XMLTV *-- supported*
- Known standard
- Used by iptvsimple natively
- Requires parsing in IPTV Manager
- Some add-ons may have this information already in XMLTV format

#### JSON (XMLTV-based) *-- preferred*
- Easy for add-ons to integrate in Python
- Extensible
- Maps to XMLTV, which is used by iptvsimple natively
- Known standard