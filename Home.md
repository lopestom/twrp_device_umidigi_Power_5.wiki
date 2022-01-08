Welcome to the twrp_device_umidigi_Power_5 wiki!
-------------------------------------------------------------------
This is the DT for Umidigi Power 5 MT6765_62 A11. The major problem is about encrypt_decrypt mode Trustkernel. If you can look more about that with reference so click in the website. Maybe you can see @ADeadTrousers DT for know better so search ADeadTrousers/twrp_device_Unihertz_Atom_LXL

Considerations: Since TeamWin can't do good updates to its repository and it's specific to qualcomm devices (obviously there's more development and developers involved - you can't complain because there's more stuff), still the size of the recovery partition or boot devices Mediatek basics are still small (32MB ~ 41MB). Other Mediatek devices with recognized Xiaomi-Redmi brands; Realme or Infinix already have the boot partition with sizes from 67 to 128MB.

But I still wonder why keep a lyric font file in \ramdisk\twres\fonts\DroidSansFallback.ttf folder with size of 3.7MB?! This is because some files related to encryption and decryption have sizes from 1.8 to 2.6MB and cannot be placed directly in the DT. But compiling the TWRP and having the boot.img(TWRP) file you can unpack, remove or replace the DroidSansFallback.ttf source file with a smaller one, put the files related to encryption, repack again to img and then we have a smaller file that 32MB. Finally you can install the img file on the partition and test.

Another option is to condition in DT the bootimage partition size to 41MB. However it is necessary to unpack the img and dance with the DroidSansFallback.ttf font file, repack and blablabla.

File Size can solved.
------------------------------------
Unpacking the new bootTWRP I discover with full languagues false cannot created the font with 3.6MB So I tested compiling today (01-07-2022) with 32MB and sucess. Thanks TeamWin!


Problem with touch screen
----------------------------
These lines solve touch screen for devices with \vendor\firmware\*files_for_touch_screen*
#TW_SCREEN_BLANK_ON_BOOT := true => this make conflict
TW_NO_SCREEN_BLANK := true

*files_for_touch_screen*
compatible ="focaltech,fts","novatek,NVT-ts-spi","mediatek,himax_touch"