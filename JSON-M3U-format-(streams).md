The JSON-M3U format (aka. json streams) is an alternative format for the M3U8 format (as used by Kodi's PVR IPTV Simple add-on) to list TV and Radio channels with all required metadata in JSON format.

*This is a draft for version 1 of the standard.*

## Original M3U8 standard
M3U (MP3 URL) is a computer file format for a multimedia playlist. One common use of the M3U file format is creating a single-entry playlist file pointing to a stream on the Internet. The created file provides easy access to that stream and is often used in downloads from a website, for emailing, and for listening to Internet radio. (see [Wikipedia](https://en.wikipedia.org/wiki/M3U))

The M3U8 standard used contains the following metadata:
| M3U8 metadata   | Needed?   | Description
|-----------------|-----------|---------------------------------------------------------
| ***name***      | Mandatory | The M3U8 name for the stream
| ***stream***    | Mandatory | The M3U8 URI for the stream
| ***runtime***   | Mandatory | The M3U8 runtime for the stream (-1 for live streams)
| **tvg-chno**    | Optional  | The TV guide channel number
| **tvg-id**      | Optional  | A TV guide text id (matching XMLTV EPG)
| **tvg-name**    | Optional  | A TV guide display name
| **tvg-logo**    | Optional  | a TV guide logo
| **group-title** | Optional  | A group name this stream is part of
| **radio**       | Optional  | If this is a Radio stream, set to `true`

> NOTE: Other keys exist and this standard can easily be extended or reused with more metadata where needed.

## New JSON-M3U standard
The JSON-M3U v1 format maps the above information in its own JSON-format.

The JSON structure for the playlist is a list of dictionaries, with each dictionary consisting of the following information:

| Channel key     | Needed?   | M3U8 map          | Description
|-----------------|-----------|-------------------|-----------------------------------------------
| **name**        | Mandatory | *name* / tvg-name | The display name
| **stream**      | Mandatory | *stream*          | The location of the file or stream
| **runtime**     | Optional  | *runtime*         | The runtime length of the stream (defaults to `-1`)
| **chno**        | Optional  | tvg-chno          | The (channel's) preset number
| **id**          | Optional  | tvg-id            | A unique id that maps to EPG data
| **logo**        | Optional  | tvg-logo          | The channel logo
| **group**       | Optional  | group-title       | The group name (typically the network or add-on name)
| **radio**       | Optional  | radio             | Is this a Radio channel? (defaults to `false`)

A typical JSON-M3U file would look like this:
```json
{
  "version": 1,
  "streams": [
    {
      "id": "vrt-een",
      "name": "Eén",
      "stream": "plugin://plugin.video.vrt.nu/play/id/vualto_een_geo",
      "logo": "https://images.vrt.be/height100/logo/een/een_LOGO_zwart.png",
      "group": "VRT NU",
      "radio": false
    },
    {
      "id": "vrt-radio1",
      "name": "Radio 1",
      "stream": "http://icecast.vrtcdn.be/radio1-high.mp3",
      "logo": "https://images.vrt.be/height100/logos/radio1.png",
      "group": "VRT Radio",
      "radio": true
    }
  ]
}
```

### stream
The `stream` value could be:
- an internet URL pointing to an actual stream
  (e.g. `http://icecast.vrtcdn.be/radio1-high.mp3`
- a local file (either absolute or relative)
- a Kodi plugin URL pointing to an add-on entry that starts playing the channel
  (e.g. `plugin://plugin.video.vrt.nu/play/id/vualto_een_geo`)
  **(Kodi-specific)**

### logo
The `logo` value could be:
- an internet URL hosting the channel logo
  (e.g. `https://images.vrt.be/height100/logo/een/een_LOGO_zwart.png`)
- a local file (either absolute or relative)
- a Kodi special URL, typically shipping with an add-on
  (e.g. `special://home/addons/plugin.video.vtm.go/resources/logos/vtm.png`)
  **(Kodi-specific)**


## Kodi IPTV Manager
This standard was designed to be used by Kodi's IPTV Manager but strives to become a more complete alternative for the existing M3U format. Therefore this can be extended to new functionality when this is needed.

The Kodi IPTV Manager only supports the following keys for each stream:
- **name** (mandatory)
- **stream** (mandatory)
- **id** *(needed when EPG data is available)*
- **logo** *(uses add-on logo when missing)*
- **group** *(uses add-on name when missing)*
- **radio** *(when the stream is a radio stream)*