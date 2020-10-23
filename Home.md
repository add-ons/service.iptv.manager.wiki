# IPTV Manager
This service add-on allows supported Kodi add-ons to integrates their Live TV and Radio Channels in the Kodi TV and Radio integration.

IPTV Manager will periodically poll supported Kodi add-ons for channel and EPG data, and generate a new M3U playlist and
XMLTV file that Kodi's [IPTV Simple](https://github.com/kodi-pvr/pvr.iptvsimple) PVR addon can use. IPTV Manager
does not require a backend like TVHeadend since it handles all the streams inside Kodi. This is also the only way 
(that we know of) to play DRM protected streams with the Kodi TV integration.

> **Note:** IPTV Manager is still under development, and things might still change. The goal is to create an Add-on that
> can be included in the Kodi Add-on Repository, so we need to find a way that works best.

## Screenshots
<table>
  <tr>
    <td><img src="https://github.com/add-ons/service.iptv.manager/blob/master/resources/screenshot01.jpg?raw=true" width=270></td>
    <td><img src="https://github.com/add-ons/service.iptv.manager/blob/master/resources/screenshot02.jpg?raw=true" width=270></td>
    <td><img src="https://github.com/add-ons/service.iptv.manager/blob/master/resources/screenshot03.jpg?raw=true" width=270></td>
  </tr>
  <tr>
    <td><img src="https://github.com/add-ons/service.iptv.manager/blob/master/resources/screenshot04.png?raw=true" width=270></td>
    <td><img src="https://github.com/add-ons/service.iptv.manager/blob/master/resources/screenshot05.png?raw=true" width=270></td>
    <td><img src="https://github.com/add-ons/service.iptv.manager/blob/master/resources/screenshot06.png?raw=true" width=270></td>
  </tr>
</table>

Skin: [Arctic: Zephyr 2](https://forum.kodi.tv/showthread.php?tid=339791)

## Supported Add-ons
See [[Stakeholders]] for a list of add-ons that support IPTV Manager.

## Development
If you want to integrate your own add-on with IPTV Manager, you can find more information in the 
[[Integration]] document.

## Credits
* Huge thanks to [IPTV Simple](https://github.com/kodi-pvr/pvr.iptvsimple)
* We got inspiration from the [IPTV Merge](https://www.matthuisman.nz/2019/02/iptv-merge-kodi-add-on.html) addon from
  Matt Huisman, but decided to do things a bit differently.