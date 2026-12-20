# Obscure Systems Games DB for MiSTer - RCA COSMAC VIP

Collection of RCA COSMAC VIP software for the [MiSTer core](https://github.com/meauxdal/COSMAC-VIP_MiSTer/tree/dev). Source: COSMAC-VIP-1G1R-v2.2.zip.

Contains the source collection’s VIP binaries, Studio II programs adapted to VIP, CHIP-8, CHIP-8X and Super-CHIP files, organized by their supplied categories. The expanded development core supports these formats and up to 32 KiB RAM. Use the corresponding OSD loader and expansion settings; `.sc8` games need 32 KiB and boot3.rom, `.c8x` needs boot2.rom. The stable tester core has fewer features. BIOS/monitor ROM files and Experimental/Testing groups are retained in the original source ZIP. Compatibility of individual programs remains to be tested.

### How to install

Add the following entry to `downloader.ini` on the root of your MiSTer SD card and run MiSTer Downloader or Update All.

```ini
[ajgowans/osgdb-cosmacvip]
db_url = https://raw.githubusercontent.com/ajgowans/osgdb-cosmacvip/db/db.json.zip
```
