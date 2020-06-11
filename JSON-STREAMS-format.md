The JSON-STREAMS format is an alternative format for the M3U8 format (as used by Kodi's PVR IPTV Simple add-on) to list TV and Radio channels with all required metadata in JSON format.

## JSON-STREAMS format

*This is a draft for version 1 of the standard.*

The JSON structure for the playlist is a list of dictionaries, with each dictionary consisting of the following information.

## Attributes

| Attribute | Required  | Description
|-----------|-----------|-----------------------------------------------
| `name`    | Yes       | The display name of the channel.
| `stream`  | Yes       | The `plugin://`-endpoint to call to play the live stream.
| `id`      | No        | A unique id that maps to a key in the JSON-EPG.
| `logo`    | No        | The logo for the channel.
| `preset`  | No        | The channel's preferred number.
| `group`   | No        | The group name. Defaults to the name of the Add-on.
| `radio`   | No        | Defines if this is a Radio channel. Defaults to `false`
| `vod`     | No        | The `plugin://`-endpoint with some supported placeholders to play a video on demand stream by air date.

## More information

* `stream`  
  This is the endpoint that will be called when the channel should play. If no live channel is available, an appropriate error should be shown instead.

  Example: `plugin://plugin.video.example/play/id/vualto_een_geo`

* `logo`  
  This can be an URL to an online image, or a `special://`-URI for a logo embedded in the Add-on itself.  

  Example: `special://home/addons/plugin.video.example/resources/logos/radio1.png`

* `vod`  
  This is the endpoint that will be called when video on demand content is requested from the EPG. The endpoint
  should contain one of the placeholders below. It's the responsibility of the Add-on to lookup the right program. Note that the timestamps might be outdated when the EPG is renewed since it was last downloaded, so it's recommended to use more then just the `{start}` placeholder.
  * `{start}`: the time when the program will start in `YYYY-MM-DDTHH:MM:SS` format. 
  * `{stop}`: the time when the program will end in `YYYY-MM-DDTHH:MM:SS` format. 
  * `{duration}`: the duration of the program in seconds.

  Example: `plugin://plugin.video.example/play/bbc1/airdate/{start}/{stop}`


### Example
```json
{
  "version": 1,
  "streams": [
    {
      "id": "een.be",
      "name": "Eén",
      "stream": "plugin://plugin.video.example/play/id/vualto_een_geo",
      "logo": "https://example.com/logo/een.png",
      "group": "VRT TV",
      "radio": false,
      "vod": "plugin://plugin.video.example/play/eenbe/airdate/{date}"
    },
    {
      "id": "radio1.be",
      "name": "Radio 1",
      "stream": "http://icecast.vrtcdn.be/radio1-high.mp3",
      "logo": "special://home/addons/plugin.video.example/resources/logos/radio1.png",
      "group": "VRT Radio",
      "radio": true
    }
  ]
}
```

<!--

## Kodi IPTV Manager
This standard was designed to be used by Kodi's IPTV Manager, but could be extended to new functionality when this is needed.

Kodi's IPTV Manager uses the JSON-STREAMS format for listing TV and Radio channels (IP TV streams) only. For that reason it only supports the following keys for each stream:
- **name** (mandatory)
- **stream** (mandatory)
- **id** *(needed when EPG data is available)*
- **logo** *(uses add-on logo when missing)*
- **group** *(uses add-on name when missing)*
- **radio** *(when the stream is a radio stream)*

Currently the keys **preset** and **runtime** will be unused/ignored (**runtime** will be set to `-1` by IPTV Manager).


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

-->