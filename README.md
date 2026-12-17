# tile

Collection of tiles

## EGM2008 geoid undulation

`/egm2008/{z}/{x}/{y}.png`\
Zoom Level: 5 (deprecated)\
Derived from [EGM2008](https://earth-info.nga.mil/) 2.5 Minute Interpolation Grid\
Follows [GSI DEM tile specification](https://maps.gsi.go.jp/development/demtile.html)
(TL;DR let x be RRGGBB interpreted as a signed 24-bit integer. h [m] = x/100)\
Zoom Level: 6\
Derived from EGM2008 Spherical Harmonics\
Follows GSI DEM tile specification

## JPGEO2024 geoid undulation

`/jpgeo2024/{z}/{x}/{y}.png`\
Zoom Level: 6\
Derived from [JPGEO2024](https://service.gsi.go.jp/kiban/app/geoid/) + Hrefconv\
Follows GSI DEM tile specification\
Use Approval: 測量法に基づく国土地理院長承認(使用)R 8JHs 681
