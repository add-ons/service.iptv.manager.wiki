The JSON-M3U format (aka. json streams) is an alternative format for the M3U8 format (as used by Kodi's PVR [IPTV Simple add-on](https://kodi.wiki/view/Add-on:IPTV_Simple_Client)) to list TV and Radio channels with all required metadata in JSON format.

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
| **tvg-shift**   | Optional  | Defines the amount of time, in hours, to shift the EPG
| **group-title** | Optional  | A group name this stream is part of
| **radio**       | Optional  | If this is a Radio stream, set to `true`

> NOTE: Other keys exist and this standard can easily be extended or reused with more metadata where needed.

### Example
```m3u8
#EXTM3U
#EXTINF:-1 tvg-name="Eén kanaal" group-title="VRT NU" tvg-logo="https://images.vrt.be/height100/logo/een/een_LOGO_zwart.png",Eén
plugin://plugin.video.vrt.nu/play/id/vualto_een_geo

#EXTINF:-1 radio="true" tvg-name="Radio 1 Classics" group-title="VRT Radio" tvg-logo="https://images.vrt.be/height100/logos/radio1.png",Radio 1
http://icecast.vrtcdn.be/radio1_classics_high.mp3
```

## New JSON-M3U standard
The JSON-M3U v1 format maps the above information in its own JSON-format.

The JSON structure for the playlist is a list of dictionaries, with each dictionary consisting of the following information:

| Stream key  | Needed?   | Description
|-------------|-----------|-----------------------------------------------
| **name**    | Mandatory | The display name<br>*→ maps to M3U8 name / tvg-name*
| **stream**  | Mandatory | The location of the file or stream<br>*→ maps to M3U8 stream*
| **id**      | Optional  | A unique id that maps to EPG data<br>*→ maps to tvg-id*
| **logo**    | Optional  | The stream logo<br>*→ maps to tvg-logo*
| **preset**  | Optional  | The (channel's) preset number<br>*→ maps to tvg-chno*
| **runtime** | Optional  | The runtime length of the stream, defaults to `-1`<br>*→ maps to M3U8 runtime*
| **shift**   | Optional  | The shift in hours for the EPG
| **group**   | Optional  | The group name (typically the network or add-on name)<br>*→ maps to group-title*
| **radio**   | Optional  | Is this a Radio channel? Defaults to `false`<br>*→ maps to radio*

### Example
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

#### stream
The `stream` value could be:
- a local file (either absolute or relative)
- an internet URL pointing to an actual stream
  (e.g. `http://icecast.vrtcdn.be/radio1-high.mp3`
- a Kodi plugin URL pointing to an add-on entry that starts playing the channel
  (e.g. `plugin://plugin.video.vrt.nu/play/id/vualto_een_geo`)
  **(Kodi-specific)**

#### logo
The `logo` value could be:
- a local file (either absolute or relative)
- an internet URL hosting the channel logo
  (e.g. `https://images.vrt.be/height100/logo/een/een_LOGO_zwart.png`)
- a Kodi special URL, typically shipping with an add-on
  (e.g. `special://home/addons/plugin.video.vtm.go/resources/logos/vtm.png`)
  **(Kodi-specific)**


## Kodi IPTV Manager
This standard was designed to be used by Kodi's IPTV Manager but strives to become a more complete alternative for the existing M3U format. Therefore this can be extended to new functionality when this is needed.

Kodi's IPTV Manager uses the JSON M3U format for listing TV and Radio channels (IP TV streams) only. For that reason it  only supports the following keys for each stream:
- **name** (mandatory)
- **stream** (mandatory)
- **id** *(needed when EPG data is available)*
- **logo** *(uses add-on logo when missing)*
- **group** *(uses add-on name when missing)*
- **radio** *(when the stream is a radio stream)*

Currently the keys **preset** and **runtime** will be unused/ignored (**runtime** will be set to `-1` by IPTV Manager).