A list of common problems and known solutions.

## Installing IPTV Manager fails because pvr.iptvsimple is not available
The **pvr.iptvsimple** add-on is a binary Kodi add-on. On many systems binary add-ons ship with Kodi, but on more generic Linux platforms binary add-ons ship as separate OS packages. If Kodi reports that **pvr.iptvsimple** is missing from your system, please install one of the below packages:

- **Debian** → `apt-get install kodi-pvr-iptvsimple`
- **Fedora** → `dnf install kodi-pvr-iptvsimple`
- **Ubuntu** → `apt-get install kodi-pvr-iptvsimple`


## I do not have a TV or Radio section in my Kodi main menu
Depending on the Kodi skin you have installed, the TV and Radio sections can be disabled from the Skin settings. In case you suspect this may be the issue, go to:

> **» Kodi settings » Interface » Skin » Configure skin… » Main menu items**

Then enable the **TV** and **Radio** entries in the listing.


## The same channels are offered by multiple add-ons
Sometimes multiple add-ons offer the same Live TV or Radio channels to IPTV Manager, and this may be confusing and unwanted. If you are in this case, know that the Kodi PVR backend includes a **Channel manager** which allows you to enable or disable specific channels.

This **Channel manager** is available from:

> **» Kodi settings » PVR & Live TV » General » Channel manager**

From this menu you can enable and disable specific TV and Radio channels. Another alternative is to hide the unwanted channels from:

> **» Kodi settings » PVR & Live TV » General » Group manager**