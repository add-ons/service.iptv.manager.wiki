IPTV Manager was design with add-on developers in mind. We wanted to make it as easy as possible to integrate your existing channels and EPG information with IPTV Manager.

## Design
For this we decided that add-ons
- do not require a separate service for communication
- decide for themselves how they will get called by IPTV Manager
- map the information they already have using simple JSON formats
- can integrate with little effort and clean, simple code (see example below)

> **NOTE:** If you like to understand why we decided to design IPTV Manager the way it works now, please read the [[Design]] wiki page for the decisions and rationale.

## Advertise support to IPTV Manager
Add-ons can advertise they support IPTV Manager by simply adding the following values to their add-on's settings.xml:

|Setting          |Required|Description              |Example
|-----------------|--------|-------------------------|--------------------------------------------
|iptv.enabled     | yes    |Opt-in on polling        |true
|iptv.channels_uri| yes    |Endpoint for Channel data|plugin://plugin.video.example/iptv/channels
|iptv.epg_uri     | no     |Endpoint for EPG data    |plugin://plugin.video.example/iptv/epg

## Sending channel and EPG data to IPTV Manager
When IPTV Manager detects that your add-on has `iptv.enabled` set to `true` it will query for channel and EPG information to integrate with PVR IPTV Simple. Using the above example, IPTV Manager will call `plugin://plugin.video.example/iptv/channels?port=XYZ` and `plugin://plugin.video.example/iptv/epg?port=XYZ`

And your add-on replies to these requests by opening a socket to the provided port and dumping the requested JSON-structured information ([[JSON-M3U format]] for channel listings and [[JSONTV format]] for EPG data). IPTV Manager will integrate this information in the M3U and XMLTV files used by the IPTV Simple PVR add-on.

It is as simple as that.

## Example code
An add-on wanting to implement IPTV Manager support can use the below example to extend.

```python
# -*- coding: utf-8 -*-
"""IPTV Manager Integration module"""

import json
import socket


class IPTVManager:
    """Interface to IPTV Manager"""

    def __init__(self, port):
        """Initialize IPTV Manager object"""
        self.port = port

    def via_socket(func):
        """Send the output of the wrapped function to socket"""

        def send(self):
            """Decorator to send over a socket"""
            sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
            sock.connect(('127.0.0.1', self.port))
            try:
                sock.send(json.dumps(func(self)))
            finally:
                sock.close()

        return send

    @via_socket
    def send_channels(self):
        """Return JSON-M3U formatted information to IPTV Manager"""
        from resources.lib.channels import CHANNELS
        channels = []
        for entry in CHANNELS:
            channels.append(dict(
                id=entry.get('id'),
                name=entry.get('label'),
                logo=entry.get('logo'),
                stream=entry.get('url'),
            ))
        return dict(version=1, streams=channels)

    @via_socket
    def send_epg(self):
        """Return JSONTV formatted information to IPTV Manager"""
        from resources.lib.tvguide import TVGuide
        epg_data = TVGuide().get_epg_data()
        return dict(version=1, epg=epg_data)
```

It can be used like this in the add-on's routing part (here we use the popular **routing** module):
```python
import routing
plugin = routing.Plugin()


@plugin.route('/iptv/channels')
def iptv_channels():
    """Return JSON-M3U formatted data for all live channels"""
    from resources.lib.iptvmanager import IPTVManager
    port = int(plugin.args.get('port')[0])
    IPTVManager(port).send_channels()


@plugin.route('/iptv/epg')
def iptv_epg():
    """Return JSONTV formatted data for all live channel EPG data"""
    from resources.lib.iptvmanager import IPTVManager
    port = int(plugin.args.get('port')[0])
    IPTVManager(port).send_epg()
```