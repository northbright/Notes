# Test SD Card using H2testw

## Problem
* Purchased 2 Toshiba SD Cards(SD-K08G)
* Need to test if they're OK

## Solution
Run H2testw(for Windows) to test the SD cards.

* Download H2test2
  * H2testw's offical site is <https://www.heise.de> and it's **VERY** hard to visit from China
  * If you search `H2test2` and get the result: <https://h2testw.org/>. It's **NOT** offical site.
  * Downloading it from [SoftPedia](https://www.softpedia.com/get/System/System-Miscellaneous/H2testw.shtml) is recommeded for China users
  * SHA-256 of `h2testw_1.4.zip`
    * from SoftPedia: `0d54b8beca3bc2ebfab543dbe793d52658d278538f9062b816fb77abe2dac187`
    * from h2testw.org: `0d54b8beca3bc2ebfab543dbe793d52658d278538f9062b816fb77abe2dac187`
  * Even they're same, [SoftPedia](https://www.softpedia.com/get/System/System-Miscellaneous/H2testw.shtml) is prefered
  * Check this post: [H2testwの非公式サイトに注意。公式サイトは「www.heise.de」です](https://blog.halpas.com/archives/19450). You may translate it using AI.

* Format the SD card(e.g. FAT32 or exFat) before test
* Launch H2testw on Windows
* Select SD card target
* Click "Write + Verify"

## References
* [H2testwの非公式サイトに注意。公式サイトは「www.heise.de」です](https://blog.halpas.com/archives/19450)
* [扩容U盘TF卡检测工具H2testw](https://zhuanlan.zhihu.com/p/30860048910)
