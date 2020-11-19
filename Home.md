Welcome to the yogabook-linux wiki!

## Ubuntu installation on the Windows Yoga Book (YB1-X91*)

1. Connect the powered OTG USB hub to the tablet, connect USB keyboard and mouse to it.
2. Download the Ubuntu 20.10 .iso image and copy it to USB pen drive (with dd, Balena Etcher etc.)
3. Insert the USB drive to the hub
4. Power on the tablet with VolumeUp key pressed
5. Select the USB drive in boot menu
6. Install Ubuntu as usual, boot into the new system
7. Open the terminal emulator
8. Install the android-libbase package: `sudo apt install android-libbase`
9. Copy the archive [ubuntu-yb.tar.gz](https://github.com/jekhor/yogabook-linux/releases/download/livecd-5.10-rc3-1/ubuntu-yb.tar.gz) to the tablet, unpack it, go inside:
`tar xavf ubuntu-yb.tar.gz; cd ubuntu-yb`
10. Install the linux-image and wireless-regdb packages: `sudo dpkg -i linux-image-5.10.0-rc3-amd64_5.10~rc3-1_amd64.deb wireless-regdb_2020.04.29-2_all.deb`
11. Copy contents of 'rootfs' directory to the root fs: `sudo cp -r rootfs/* /`
12. Reboot