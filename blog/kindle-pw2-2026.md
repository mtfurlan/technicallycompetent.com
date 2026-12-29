---
title:  "jailbreaking a kindle paperwhite 2 in 2026: certs edition"
---

after the [cert thing](/blog/kindle-pw2-2025/) broke things last year, I finally fixed it

also got koreader working


## What I have
* Kindle Paperwhite 2 / PW2 / Kindle Paperwhite 6th Gen
* `system/version.txt`: `Kindle 5.6.1.0.6 (258893 001)` née `Kindle 5.4.0 (206145 050)`
* Serial: `909D42204`…


steps: (just doing what [PeterS did](https://www.mobileread.com/forums/showpost.php?p=4531322&postcount=1424))
1. Factory Reset 5.4.0
2. k5 jailbreak
3. kual, kual+, rescue pack, mr package installer
4. [cert](https://www.mobileread.com/forums/showpost.php?p=4506164&postcount=1295)
5. update to [5.6.1.0.6](https://s3.amazonaws.com/G7G_FirmwareUpdates_WebDownloads/update_kindle_paperwhite_v2_5.6.1.0.6.bin)
6. disable ota with `update.bin.tmp.partial` dir
7. kual works!

[koreader](https://github.com/koreader/koreader/wiki/Installation-on-Kindle-devices#3-manual-copying-and-booklet)
1. install the pw2 koreader package
2. instal the [bookmarklet](https://github.com/yparitcher/KUAL_Booklet/releases) with mrpackages
