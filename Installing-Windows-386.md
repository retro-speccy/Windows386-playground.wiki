In the following, as with MS-DOS, we will do the installation from virtual floppy discs, getting as close to the real experience here. You'll again have to imagine jockeying floppy discs and the screeching sound of the floppy disc drive while moving it's heads.

## Prerequisites

### 1. Windows/386 installation floppy disc images

Get the latest version of Windows/386, 2.11.

Download e.g. from [winworldpc.com](https://winworldpc.com/product/windows-20/windows-386), and unzip into a subdirectory (we will assume *win211386*).

## Install Windows/386

Start up your DOS-PC, put the first disc into the virtual floppy drive and get ablazed by Microsoft's flashy Windows/386 installer!

We will start up the virtual PC with the first floppy disc already inserted. The Windows/386 install floppies are not bootable, but are intended to be be run from MS-DOS. To prevent the PC from trying to boot from the floppy disc, change the boot order (see command line option in the command below):

```bash
qemu-system-i386 -machine type=isapc -cpu base -m 16M -k de \
                 -vga cirrus -rtc base=localtime \
                 -name "Virtual 386-PC" \
                 -boot order=ca \
                 -no-fd-bootchk \
                 -no-shutdown \
                 -monitor stdio \
                 -drive file=drive_c.img,driver=raw,index=0,media=disk \
                 -drive file=drive_d.img,driver=raw,index=1,media=disk \
                 -floppy file=/path/to/windows/setup/Disk1.img,if=floppy,index=0,readonly=on
```

```bash
C:\>a:
A:\>setup
```

Windows/386 has been shipped on four disks. In the downloaded image, the disks are just named 1, 2, 3 and 4. However, Microsoft's flashy Windows/386 installer references them by name. On the real disks, this has been printed on the label. The following table will give you a hand in case you do not own a real copy of Windows/386:

1. Disc: Setup, Displays 1
1. Disc: Displays 2, Utilities 1
1. Disc: Utilities 2, Fonts
1. Disc: Applications

### How to change floppy discs

When installing programs which do not fit onto one floppy disk, users are prompted to change the floppy disk in the floppy disk drive. To accomplish this virtually follow the steps below.

Play attention to "insert" the right floppy, they are not necessarily required in sequence.

1. Press `Ctrl-Alt-2` to start Qemu's monitor screen
2. Type `eject fda⏎`, then `change fda /path/to/new/floppy.img⏎`
3. Press `Ctrl-Alt-1` to return to the installation procedure on the virtual PC

### Installing Windows/386

The Windows installer will guide you through the setup process.

* Mouse: When selecting a mouse, select first MS Mouse. If you cannot move the mouse pointer later when trying Windows/386, restart the installation process and select and other type of mouse.
* Printer: As we have not configured a virtual or a real printer to your Virtual PC, you can select _no printer_. Unfortunately, there has been no _Print to PDF_ in 1987.
* Graphics: Select _EGA_, which will give you the best graphics option, with a whopping 640x350 pixels of screen estate.

*Fun fact:* to select German localization, `West Germany` has to be selected in the menu (scroll down with cursor key, list does not fit onto screen and scrolling possibility is not obvious).
Those where the times in 1987, an installation of Windows in the [German Democratic Republic](https://en.wikipedia.org/wiki/East_Germany) was [prohibited](https://en.wikipedia.org/wiki/Coordinating_Committee_for_Multilateral_Export_Controls) and very unlikely anyhow.

### Changes to your Virtual PC

The Windows Installer will copy the files needed to run Windows/386 to the hard disk of your Virtual PC.

At the end of the installation process, the Windows Installer will ask you for permission to update the MS-DOS start-up scripts `config.sys`and `autoexec.bat`. Accept the defaults.

### Test your Windows/386

To make changes effective, reboot your virtual PC by entering the following at the QEMU monitor prompt:

```bash
(qemu) system_reset
```

Now the big moment has arrived! Test Windows/386 by typing the following commands at the MS-DOS prompt:

```bash
cd win386⏎
win386⏎
```

## Next step

Use your retro PC (chapter not yet ready)
