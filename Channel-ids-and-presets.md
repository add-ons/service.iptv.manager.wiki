IPTV Manager supports channel presets coming from the add-on.

## Predefined channel preset profiles per regio/language
Obviously this is not very useful, except maybe for regional channels. We think that it is better that IPTV Manager supports custom (regional) channel presets. This would mean that IPTV Manager either auto-selects channel preset profiles based on Country/Region + Language, or leaves it up to the user to select a preset profile from a list.

Users can then contribute these channel preset lists with this project.

## Conventions
The below list is a convention that both IPTV Manager as well as add-ons and EPG providers can use to align much better.

Over time we would like to see the presets end up in a channel preset profile per region.
 
### Flanders (nl_BE)
|Channel                      |EPG                       |Network  |IPTV Manager|Telenet|Proximus
|-----------------------------|--------------------------|---------|-----------:|------:|-------:
|één                          |een.be                    |VRT      |           1|      2|       1
|Canvas                       |canvas.be                 |VRT      |           2|      4|       2
|VTM                          |vtm.be                    |DPG Media|           3|      1|       3
|VIER                         |vier.be                   |SBS BE   |           4|      3|       4
|VIJF                         |vijf.be                   |SBS BE   |           5|      6|       5
|ZES                          |zes.be                    |SBS BE   |           6|     14|      16
|Q2                           |q2.be                     |DPG Media|           7|      5|       6
|CAZ                          |caz.be                    |DPG Media|           8|      9|       8
|CAZ 2                        |caz2.be                   |DPG Media|           9|      ?|      18
|Vitaya                       |vitaya.be                 |DPG Media|          10|      7|       7
|Ketnet Jr                    |ketnetjr.be               |VRT      |          11|    N/A|     N/A
|Ketnet                       |ketnet.be                 |VRT      |          12|     12|      12
|VTM Kids                     |vtmkids.be                |DPG Media|          13|     34|      33
|BVN                          |bvn.be                    |         |           ?|    N/A|     N/A
|XITE                         |xite.be                   |         |           ?|     44|     N/A
|ATV (Antwerpen)              |atv.be                    |         |         201|      8|     177
|AVS (Gent)                   |avs.be                    |         |         202|      8|     178
|BRUZZ (Brussel)              |bruzz.be                  |         |         203|      8|     N/A
|Focus TV (WVL)               |focustv.be                |         |         204|      8|     179
|RingTV (Vlaamse rand)        |ringtv.be                 |         |         205|      8|     180
|ROB-tv (Oost-Brabant)        |robtv.be                  |         |         206|      8|     181
|RTV (Kempen)                 |rtv.be                    |         |         207|      8|     182
|RTV (Mechelen)               |rtv.be                    |         |         208|      8|     183
|TVL (Limburg)                |tvl.be                    |         |         208|      8|     184
|TV Oost (OVL)                |tvoost.be                 |         |         209|      8|     185
|WTV (WVL)                    |wtv.be                    |         |         210|      8|     186
|Sporza                       |sporza.be                 |VRT      |         801|    N/A|     N/A
|VRTNWS                       |vrtnws.be                 |VRT      |         802|    N/A|     N/A
|VTM Nieuws                   |vtmnieuws.be              |DPG Media|         803|      ?|       ?
|VRT Events 1                 |vrtevents1.be             |VRT      |         851|    N/A|     N/A
|VRT Events 2                 |vrtevents2.be             |VRT      |         852|    N/A|     N/A
|VRT Events 3                 |vrtevents3.be             |VRT      |         853|    N/A|     N/A
|Radio 1                      |radio1.be                 |VRT      |         901|    900|     800
|Radio 2 VLB                  |radio2vlb.be              |VRT      |         902|    901|     804
|Klara                        |klara.be                  |VRT      |         903|    904|     809
|StuBru                       |stubru.be                 |VRT      |         904|    903|     806
|MNM                          |mnm.be                    |VRT      |         905|    902|     807
|Radio 1 Classics             |radio1classics.be         |VRT      |         908|    N/A|     N/A
|Radio 2 ANT                  |radio2ant.be              |VRT      |         911|    914|     801
|Radio 2 LIM                  |radio2lim.be              |VRT      |         912|    915|     802
|Radio 2 OVL                  |radio2ovl.be              |VRT      |         913|    916|     803
|Radio 2 WVL                  |radio2wvl.be              |VRT      |         914|    917|     805
|Klara Continuo               |klaracontinuo.be          |VRT      |         916|    905|     810
|StuBru Tijdloze              |stubrutijdloze.be         |VRT      |         918|    N/A|     812
|StuBru #ikluisterbelgisch    |stubruikluisterbelgisch.be|VRT      |         919|    N/A|     N/A
|MNM Hits                     |mnmhits.be                |VRT      |         921|    906|     808
|MNM UrbaNice                 |mnmurbanice.be            |VRT      |         922|    N/A|     N/A
|MNM Back to the 90s & nillies|mnmbacktothe90snillies.be |VRT      |         923|    N/A|     N/A
|VRTNWS                       |vrtnws.be                 |VRT      |         925|    907|     811
|Ketnet Hits                  |ketnethits.be             |VRT      |         927|    N/A|     N/A
|VRT Events                   |vrtevents.be              |VRT      |         929|    N/A|     N/A
|Qmusic                       |qmusic.be                 |DPG Media|         930|    910|     820

Problem is that the known cable providers have different (sometimes useless- conventions.
- [Telenet](https://www2.telenet.be/content/dam/www-telenet-be/Corporate/referentieaanbod/Zenderkaart.pdf) *-- verouderd*
- [Telenet Vlaanderen](https://www2.telenet.be/content/dam/www-telenet-be/TB/Producten/Televisie/downloads/Zenderkaarten/Vlaanderen_2017_v02.pdf) *-- 2017*
- [Proximus](https://www.proximus.be/dam/jcr:810fbecd-d01e-4c11-836e-73cdae9ef3ca/cdn/sites/support/en/pdf/tv-channels-flanders-nl~2020-04-02-16-06-07~cache.pdf) *-- 2020*