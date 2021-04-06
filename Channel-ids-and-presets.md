IPTV Manager supports channel presets coming from the add-on.

> **NOTE:** We no longer think this is a viable idea. Now that we have experienced the situation where we have multiple add-ons providing the exact same channel (in some cases we had 4x the same channel) the numbering spins out of control. These channels also may have different quality, latency, functionality (live vs VOD) so there is no single preferred way to pick one over the other, and some add-ons offer both regional and international channels. So all this is a bit moot. Nice idea, impossible to do right in practice :disappointed: 

> **NOTE:** Presets can still be useful in those cases where a region has a defined order of preference, but this is something regional add-ons will have to work together to find a common standard. As is shown below for the Flanders region.

## Predefined channel preset profiles per regio/language
Obviously this is not very useful, except maybe for regional channels. We think that it is better that IPTV Manager supports custom (regional) channel presets. This would mean that IPTV Manager either auto-selects channel preset profiles based on Country/Region + Language, or leaves it up to the user to select a preset profile from a list.

Users can then contribute these channel preset lists with this project.

## Conventions
The below list is a convention that both IPTV Manager as well as add-ons and EPG providers can use to align much better.

Over time we would like to see the presets end up in a channel preset profile per region.
 
### Flanders (nl_BE)
|    # | Channel               | EPG           | Network   | Telenet | Proximus | TV Vlaanderen |
| ---: | --------------------- | ------------- | --------- | ------: | -------: | ------------: |
|    1 | één                   | een.be        | VRT       |       2 |        1 |             1 |
|    2 | Canvas                | canvas.be     | VRT       |       4 |        2 |             2 |
|    3 | VTM                   | vtm.be        | DPG Media |       1 |        3 |             3 |
|    4 | Play4                 | play4.be      | SBS BE    |       3 |        4 |             4 |
|    5 | Play5                 | play5.be      | SBS BE    |       6 |        5 |             6 |
|    6 | Play6                 | play6.be      | SBS BE    |      14 |       16 |             9 |
|    7 | VTM 2                 | vtm2.be       | DPG Media |       5 |        6 |             5 |
|    8 | VTM 3                 | vtm3.be       | DPG Media |       7 |        7 |             7 |
|    9 | VTM 4                 | vtm4.be       | DPG Media |       9 |        8 |             8 |
|   10 | CAZ 2                 | caz2.be       | DPG Media |      23 |       18 |            10 |
|   11 | Ketnet Jr             | ketnetjr.be   | VRT       |     N/A |      N/A |           N/A |
|   12 | Ketnet                | ketnet.be     | VRT       |      12 |       12 |            12 |
|   13 | VTM Kids              | vtmkids.be    | DPG Media |      34 |       33 |            11 |
|   17 | Play7                 | play7.be      | SBS BE    |       ? |        ? |             ? |
|    ? | BVN                   | bvn.be        |           |     N/A |      N/A |            19 |
|   20 | Q-music               | qmusic.be     | DPG Media |      39 |      N/A |               |
|   21 | XITE                  | xite.be       |           |      44 |      N/A |               |
|  201 | ATV (Antwerpen)       | atv.be        | Mediahuis |       8 |      177 |            65 |
|  202 | AVS (Gent)            | avs.be        |           |       8 |      178 |               |
|  203 | BRUZZ (Brussel)       | bruzz.be      |           |       8 |      N/A |               |
|  204 | Focus TV (WVL)        | focustv.be    |           |       8 |      179 |               |
|  205 | RingTV (Vlaamse rand) | ringtv.be     |           |       8 |      180 |               |
|  206 | ROB-tv (Oost-Brabant) | robtv.be      | Mediahuis |       8 |      181 |               |
|  207 | RTV (Kempen)          | rtv.be        |           |       8 |      182 |               |
|  208 | RTV (Mechelen)        | rtv.be        |           |       8 |      183 |               |
|  208 | TVL (Limburg)         | tvl.be        | Mediahuis |       8 |      184 |            66 |
|  209 | TV Oost (OVL)         | tvoost.be     | Mediahuis |       8 |      185 |            64 |
|  210 | WTV (WVL)             | wtv.be        |           |       8 |      186 |               |
|  801 | Sporza                | sporza.be     | VRT       |     N/A |      N/A |               |
|  802 | VRTNWS                | vrtnws.be     | VRT       |     N/A |      N/A |               |
|  803 | VTM Nieuws            | vtmnieuws.be  | DPG Media |       ? |        ? |               |
|  851 | VRT Events 1          | vrtevents1.be | VRT       |     N/A |      N/A |               |
|  852 | VRT Events 2          | vrtevents2.be | VRT       |     N/A |      N/A |               |
|  853 | VRT Events 3          | vrtevents3.be | VRT       |     N/A |      N/A |               |
|    . |  |  |  |  |  |  |
|  901 | Radio 1                       | radio1.be                  | VRT       |     900 |      800 |               |
|  902 | Radio 2 VLB                   | radio2vlb.be               | VRT       |     901 |      804 |               |
|  903 | Klara                         | klara.be                   | VRT       |     904 |      809 |               |
|  904 | StuBru                        | stubru.be                  | VRT       |     903 |      806 |               |
|  905 | MNM                           | mnm.be                     | VRT       |     902 |      807 |               |
|  906 | Q-music                       | qmusic.be                  | DPG Media |     910 |      820 |               |
|  907 | Joe                           | joe.be                     | DPG Media |     911 |      821 |               |
|  908 | Nostalgie                     | nostalgie.be               | Mediahuis |     918 |      865 |               |
|  909 | Topradio                      | topradio.be                |           |     913 |      N/A |               |
|  910 | NRJ                           | nrj.be                     | Mediahuis |     943 |      N/A |               |
|  920 | Radio 1 Classics              | radio1classics.be          | VRT       |     N/A |      N/A |               |
|  921 | Radio 1 Lage Landenlijst      | radio1lagelandenlijst.be   | VRT       |     N/A |      N/A |               |
|  923 | Radio 2 Bene Bene             | radio2benebene.be          | VRT       |     N/A |      N/A |               |
|  924 | Radio 2 Unwind                | radio2unwind.be            | VRT       |     N/A |      N/A |               |
|  925 | Radio 2 ANT                   | radio2ant.be               | VRT       |     914 |      801 |               |
|  926 | Radio 2 LIM                   | radio2lim.be               | VRT       |     915 |      802 |               |
|  927 | Radio 2 OVL                   | radio2ovl.be               | VRT       |     916 |      803 |               |
|  928 | Radio 2 WVL                   | radio2wvl.be               | VRT       |     917 |      805 |               |
|  929 | Klara Continuo                | klaracontinuo.be           | VRT       |     905 |      810 |               |
|  930 | StuBru Tijdloze               | stubrutijdloze.be          | VRT       |     909 |      812 |               |
|  931 | StuBru #ikluisterbelgisch     | stubruikluisterbelgisch.be | VRT       |     N/A |      N/A |               |
|  932 | StuBru Bruut                  | stubrubruut.be             | VRT       |     N/A |      N/A |               |
|  933 | StuBru Hooray                 | stubruhooray.be            | VRT       |     N/A |      N/A |               |
|  934 | StuBru Untz                   | stubruuntz.be              | VRT       |     N/A |      N/A |               |
|  940 | MNM Hits                      | mnmhits.be                 | VRT       |     906 |      808 |               |
|  941 | MNM Juice                     | mnmjuice.be                | VRT       |     N/A |      N/A |               |
|  942 | MNM Back to the 90s & nillies | mnmbacktothe90snillies.be  | VRT       |     N/A |      N/A |               |
|  944 | Ketnet Hits                   | ketnethits.be              | VRT       |     N/A |      N/A |               |
|  950 | VRTNWS                        | vrtnws.be                  | VRT       |     907 |      811 |               |
|  951 | VRT Events                    | vrtevents.be               | VRT       |     N/A |      N/A |               |

Problem is that the known cable providers have different (sometimes inane) conventions.
- [Telenet](https://www2.telenet.be/content/dam/www-telenet-be/klantenservice/downloads/TEL-TVBox-VLNL-D20-200dpi-v2.pdf) *-- 2020*
- [Proximus](https://www.proximus.be/dam/jcr:810fbecd-d01e-4c11-836e-73cdae9ef3ca/cdn/sites/support/en/pdf/tv-channels-flanders-nl~2020-04-02-16-06-07~cache.pdf) *-- 2020*
- [TV Vlaanderen](https://m7cdn.io//tvvlaanderen/pdfs/zenderlijsten/zenderlijst-tv-vlaanderen-satelliet.pdf) *-- 2020*