The JSON-M3U format is an alternative format for the M3U8 format (as used by Kodi's PVR IPTV Simple add-on) to list TV and Radio channels with all required metadata in JSON format.

## Original M3U8 standard
The M3U8 standard used contains the following metadata:
| M3U8 metadata   | Needed?   | Description
|-----------------|-----------|---------------------------------------------------------
| ***name***      | Mandatory | The M3U8 name for this channel's stream
| ***url***       | Mandatory | The M3U8 url for this channel's stream
| ***runtime***   | Mandatory | The M3U8 runtime for this channel's stream (-1 for live streams)
| **tvg-chno**    | Optional  | The M3U8 channel number
| **tvg-id**      | Optional  | A unique text id for this channel
| **tvg-name**    | Optional  | A display name for this channel
| **tvg-logo**    | Optional  | A channel logo
| **group-title** | Optional  | A channel's group title
| **radio**       | Optional  | If this is a Radio channel, set to `true`

> NOTE: Other keys exist and this standard can easily be extended or reused with more metadata where needed.

## New JSON-M3U standard
The JSON-M3U v1 format maps the above information in its own JSON-format.

The JSON structure for the playlist is a list of dictionaries, with each dictionary consisting of the following information:

| Channel key     | Needed?   | M3U8 map          | Description
|-----------------|-----------|-------------------|-----------------------------------------------
| **id**          | Mandatory | tvg-id            | A unique id
| **name**        | Mandatory | tvg-name / *name* | The display name
| **url**         | Mandatory | *url*             | The location of the file or stream
| **preset**      | Optional  | tvg-chno          | The preset number
| **logo**        | Optional  | tvg-logo          | The channel logo
| **group**       | Optional  | group-title       | The group name (typically the network or add-on name)
| **radio**       | Optional  | radio             | Is this a Radio channel? (defaults to `false`)
| **runtime**     | Optional    | *runtime*         | The runtime length of the stream (defaults to `-1`)

A typical JSON-M3U file would look like this:
```json
{
  "version": 1,
  "playlist": [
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

### url
The `url` value could be:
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