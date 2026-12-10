---
title: "Thai Protogen Fursuit Registry"
desc: "I want to document lists of electronic protogen fursuits in Thailand, since those are quite rare."
date: "Last Modified"
tags: ["post", "protogen", "thailand", "registry"]
permalink: "/blog/{{ title | slugify }}.html"
---

# Thai Protogen Fursuits Registry

---

## What is this?
This is where I list and categorize protogen fursuiters in Thailand. With *rough* technical info from online social media.
Focused only on the head.

## Why?
Making "standard" protogen head is quite difficult. Notably the visor. Usually made by [vacuum forming](https://en.wikipedia.org/wiki/Vacuum_forming) PETG/PolyCarbonate sheet.
*(possibly acrylic but not recommended, due to fragility when streched thin)*.

*[PETG]: PolyEthylene Terephthalate Glycol

 - PETG sheets are hard to find in Thailand (no import), the only source I found so far is from [RS-online](https://th.rs-online.com/web/p/plastic-sheets/3346450).
 - PolyCarbonate is highly-hygroscopic, causing bubbles to form in finished result. So drying sheet is required.
 - Acrylic is fragile when stretched thin, and PVC release toxic off-gas.

And also not everyone have access to vacuum forming machine, less than 3D printers. So usual method is to DIY.

There is also dying, but the most commonly used dye are "iDye Poly" and they do sell them on Shopee.

Electronics and Frame is standard, obtainable components. 

This is also a survey to collect electronics / displays, visor source / material and base model data.

## Categories
I don't know which material they used to make the visor, unfortunately.

 - Base: Protogen head base. Most commonly [M16 MK3](https://www.thingiverse.com/thing:4894173).
 - Visor style: Base visor shape, or custom.
 - Display: Usually 8x8 Matrix LED (MAX7219), or dense RGB LED Matrix (HUB75).
 - Electronics: Which microcontroller, and additional features.

### Protogen Reference

MandoArtstudio has protogen guide and references, which you can check out
[here](https://drive.google.com/drive/folders/1LM8m-aAwUzzANcs7_JfLZA5rJwNvIhM1).

*there's Facebook, Xitter, links here. Also, fursona linked to respective owner.*

## Protogens I've found so far
Last updated: {{ page.date | postDate }}

### [Potato](https://x.com/Rusul1624)[^1]
![Potato the protogen](/assets/img/content/protogen_fursuits/potato.jpg)

##### Image Source: <https://www.furaffinity.net/view/52226449/>

So-called very first Thailand protogen, and it's a really cool one (electronic wise).

Built by [MangMuang Elektronik](https://x.com/MangMuang) (electronics), and [Yuzubu Furmaker & Clinic](https://x.com/YUZUBU_Furmaker) (fur & fabric).

*[FPGA]: Field-programmable gate array
*[OTA]: Over-the-air

 - Base: probably M16 MK3
 - Visor style: probably M16 MK3 default
 - Display: HUB75 display, with side cheek plate addressable LED
 - Electronics: ESP32 & Intel Stratix FPGA! With audio processing, Wifi & Bluetooth connectivity, and OTA update. Custom ([Protogen Smart Core](https://github.com/MangMuang/ProtogenSmartCore/))software[^2].

### [TypeZeroOne](https://www.facebook.com/profile.php?id=61596379568673)
![TypeZeroOne](/assets/img/content/protogen_fursuits/typezeroone.jpg)

##### Image Source: <https://www.facebook.com/photo.php?fbid=122219746556052239>

Based on M16 MK3, 3D printed and vacuum formed using DIY Vacuum former[^3].

Built by TypeZeroOne (base & electronics at least)
 - Base: M16 MK3
 - Visor style: M16 MK3 default
 - Display: 8x8 LED Matrix (MAX7218), two colors
 - Electronic: possibly Arduino pro mini board[^4], software unknown.

> #### NOT A SPONSORSHIP!
> TypeZeroOne is considering selling protogen kit on Facebook. (From various fursuiter, It might be possible to buy the visor from him).

### [Minty](https://www.facebook.com/prasertporn.changjai)
![Minty @ BKB 2026 - Photographed by TypeZeroOne](/assets/img/content/protogen_fursuits/minty.jpg)

##### Image Source: <https://www.facebook.com/photo/?fbid=122239816292052239>
Probably M16 MK3. Now voice reactive[^12]!

Built by ??
 - Base: probably M16 MK3
 - Visor style: looks like M16 MK3 default
 - Display: 8x8 LED Matrix (MAX7219) 2 colors (red and blue)
 - Electronic: Microphone for voice reaction *(maybe)*, software unknown

### [Vortex](https://guestdaprotogen.rf.gd)
![Vortex @ BKB 2026 - Photographed by Wasabi](/assets/img/content/protogen_fursuits/vortex.jpg)

##### Image Source: <https://www.facebook.com/photo/?fbid=122126258199403271>

~~Currently un-~~(kind of) visored protogen, custom PCB and software! The visor is from combination of car tint and plastic sheets.[^13]

Built by [Guest](https://x.com/GuestDaProtogen).
 - Base: probably M16 MK3
 - Visor style: ~~doesn't exist yet, probably will be M16 MK3 default~~ Visor is currently made of thin tinted plastic sheet.
 - Display: 8x8 LED Matrix (MAX7219) single color, with side cheek LEDs
 - Electronic: ESP32, custom PCB[^5] with internal OLED display, RGB Sidecheek[^13], Remote-selectable face[^13], custom software.

### [Theodor](https://www.facebook.com/thn.phl.sud.swath)
![Theodor @ TACRA](/assets/img/content/protogen_fursuits/theodor.jpg)

##### Image Source: <https://www.facebook.com/photo.php?fbid=1541297614441869>

This protogen is a really unique one! Custom sawed-off visor. With custom frame, probably made out of foam.

Built by Theodor
 - Base: Custom! Probably made out of foam
 - Visor style: Custom! Probably made out of tinted plastic sheets
 - Display: 8x8 LED Matrix (MAX7219) single color
 - Electronic: Unknown, software unknown

### [Frosty](https://x.com/FrostDracopyre/)
![Frosty @ Thaitails 2026](/assets/img/content/protogen_fursuits/frost.jpg)

##### Image Source: <https://www.furtrack.com/p/1820820>

Probably M16 MK3. Features HUB75 display.

Built by [RubyProtogen Studio](https://www.rubyprotogenstudio.com)[^14]
 - Base: probably M16 MK3
 - Visor style: looks like M16 MK3 default
 - Display: HUB75 Display
 - Electronic: Unknown *(unfortunately)*, software: unknown

### [Kimmix](https://x.com/kimmix00/)
![Kimmix](/assets/img/content/protogen_fursuits/kimmix.jpg)

##### Image Source: <https://x.com/kimmix00/status/2063570795922907379>
Very cool protogen! Custom PCB, Custom control software and acceleration & voice reactive and also boop-able. Check out their [GitHub](https://github.com/Kimmix/KMMX-Fursuit) for plenty technicals detail.

Built by Kimmix and [TasP0lar](https://x.com/P0larTas) (PCB)[^6].
 - Base: probably M16 MK3
 - Visor style: probably M16 MK3 default. Visor fabricated by TypeZeroOne[^7]
 - Display: HUB75 Display, with OLED HUD and side cheek LED
 - Electronic: Custom ESP32-S3 based board, with proximity sensor, accelerometer and Bluetooth connectivity.
 Software: Custom with custom bitmap face creation tool, again they're on Github.[^8]

### [Yugita Hoshita](https://www.facebook.com/YugitaHoshita)
![Yugita Hoshita @ BKB - Photographed by Theodor](/assets/img/content/protogen_fursuits/yugita.jpg)

##### Image Source: <https://www.facebook.com/photo?fbid=122151533307101064>

Also *probably* another M16 MK3. Features microphone for voice reaction and makeshift display controller remote. Also Boop-able! [^13]

Probably built by Yugita Hosita. Visor is from TypeZeroOne [^10], after the failed attempt to vacuum form. [^11]
 - Base: probably M16 MK3
 - Visor style: probably M16 MK3 default. Visor fabricated by TypeZeroOne
 - Display: 8x8 LED Matrix (MAX7218) single color. Side cheek LED
 - Electronic: Face is controllable via remote, Voice reactive using microphone, Boop-able, software: unknown

---

## Wording & Notices
"probably" = 90%
"maybe" = 50%

**ALSO!** I actually got to take a picture with one of the proot here! 

I'll probably keep this updated up to 10 of them. Starting to become less sparse than I thought.

> "Like a newborn proto, it just happens every day."
>
> \- Not The Rolling Stone

[^1]: Edited at 30-05-2026 (dd/MM/yyyy). I think Nikowari is the actual owner.
[^2]: <https://www.furaffinity.net/view/52226449/>
[^3]: Purple board <https://www.facebook.com/typezeroone/posts/pfbid0FmY8fvxszAKpS3dnN5Bj3WvPUoch2cLZHR7meBD2FEPdnQYJYVWiUd2uGb5CJqigl>
[^4]: <https://www.facebook.com/photo.php?fbid=122140578290052239>
[^5]: <https://x.com/GuestDaProtogen/status/2007837449536540718>
[^6]: <https://x.com/kimmix00/status/1717981851267338535>
[^7]: Author comment <https://www.facebook.com/photo.php?fbid=810328868701665>
[^8]: Like a lot of technical details on Github <https://github.com/Kimmix/KMMX-Fursuit>
[^9]: <https://www.facebook.com/photo/?fbid=122107744173334185&set=ecnf.61590025551311>
[^10]: Author comment <https://www.facebook.com/photo/?fbid=122120239155101064>
[^11]: <https://www.facebook.com/photo/?fbid=122113427943101064>
[^12]: <https://www.tiktok.com/@minty5961/video/7700203547119471892>
[^13]: Source: I asked them IRL from [BangkokBeast 2026](https://bangkokbeasts.com/2026/)
[^14]: <https://www.facebook.com/frost.dragonite/posts/pfbid02PvRctXMjEGkztnjg5pbk2uUD4UjqTwhNXrCnbsdq8w9i1eYWHMdtbx7RykMksDSRl>