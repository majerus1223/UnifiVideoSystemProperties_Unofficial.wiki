### **Unifi Video system.properties options**

Community documented version of advanced properties for Unifi video. These should only be used if you know what you are doing. Please do your research as some can cause **loss of data**, instability, and other unrecoverable harm to your Unifi Video installation. 

[Discussion on UBNT Video Forums regarding system.properties documentation](https://community.ubnt.com/t5/UniFi-Video-Beta/List-of-all-system-properties-options-to-add/m-p/2270280#M18271)

[Link to System.Properties official](https://help.ubnt.com/hc/en-us/articles/205202580-UniFi-system-properties-File-Explanation)



<br><br>
Example:
<br><br>

**Increase Timeout for Export Size**
##### Versions 3.5+ [Source Link](https://community.ubnt.com/t5/UniFi-Video-Beta/List-of-all-system-properties-options-to-add/m-p/2274807/highlight/true#M18385)

`export.tempdir=/path/to/location`

<br><br>
**Change Session Timeout**
##### Versions N/A [Source Link](https://community.ubnt.com/t5/UniFi-Video-Beta/List-of-all-system-properties-options-to-add/m-p/2274814/highlight/true#M18386)
`debug=true`<br>
`app.session.timeout=some value in seconds`


<br><br>
**Change Video Chunk Size**
##### Versions 3.9.4+ [Source Link](https://community.ubnt.com/t5/UniFi-Video-Beta/List-of-all-system-properties-options-to-add/m-p/2274748/highlight/true#M18384)
`ufv.cam.gop-length.seconds=2`<br>
`recording.chunk.length.seconds=2`

<br><br>
**How to add RAM Disk**
##### Versions N/A Windows [Source Link](https://community.ubnt.com/t5/UniFi-Video-Beta/List-of-all-system-properties-options-to-add/m-p/2274748/highlight/true#M18384)  |  [Official UBNT Source](https://help.ubnt.com/hc/en-us/articles/115013057668-UniFi-Video-Using-a-RAMDisk-as-a-UniFi-Video-Temporary-Directory-in-Windows)
`av.tempdir=R:\\ufvtempdirectory`<br>
`app.av.cache.space.check=true`

<br><br>
**Change Minimum Adaptive Bitrate**
##### Versions 3.9.4+ [Source Link](https://community.ubnt.com/t5/UniFi-Video-Beta/List-of-all-system-properties-options-to-add/m-p/2274748/highlight/true#M18384)
`medium.channel.motion.bitrate.kbps=750`<br>
`medium.channel.client.bitrate.kbps=150`


<br><br>
**Keepalive NVR and Cloud Connection**
##### Versions N/A [Source Link](https://community.ubnt.com/t5/UniFi-Video-Beta/List-of-all-system-properties-options-to-add/m-p/2278866/highlight/true#M18395)
`cloud.wsclient.ping.interval.ms=5000`<br>
`cloud.wsclient.ping.missed.limit=5`





