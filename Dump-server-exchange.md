# Requirement

See below for setup

* A rooted phone or [Nox emulator](https://fr.bignox.com/).
* [Python3](https://www.python.org/)
* [Frida](https://frida.re/)
* For rooted phone version, [Android platform tools](https://developer.android.com/studio/releases/platform-tools)

# Installation 

## Python 3

Install from website package, or use Windows Store on windows. Check it's working with opening a command line and type `python --version`. It should show something like this :
```
C:\>python --version
Python 3.7.2
```

## Frida

Open command line and type : `python -m pip install frida`. It should start to download the package and install frida. To verify install, type `frida --version`
```
C:\>frida --version
15.1.17
```

Download frida server here : https://github.com/frida/frida/releases . For nox, use frida-server-XXXXX-android-x86.xz . For a rooted phone, select the processor target matching your phone. Then decompress the file with any decompressing tools. Keep this file for later.

## [Emulator version ] Install Nox Player

To dump using Nox emulator, dowload and install Nox Emulator.

### Setup Nox adb

We will then need to connect the adb (Android Debug Bridge) version of nox to the emulator. To check that :

* Start nox player and wait android is completely booted.
* Ensure boot root is enabled in the parameters, inside General tab.
* Open a command line, go to nox install folder into the directory Nox\bin (where nox_adb.exe is) and type `nox_adb.exe devices`. If it show a device like this, it's working and go to next step :
```
D:\NoxVM\Nox\bin>nox_adb.exe devices
List of devices attached
127.0.0.1:62029 device
```
* If it don't work, try connecting to the default port : `nox_adb.exe connect 127.0.0.1:62001` and recheck with `nox_adb.exe devices`
* If it didn't work, type `for /f "tokens=2" %a in ('tasklist ^|findstr Nox.') do  netstat -aon | findstr %a` , you will get a list like this :
```
  TCP    127.0.0.1:56036        0.0.0.0:0              LISTENING       2720
  TCP    127.0.0.1:57001        0.0.0.0:0              LISTENING       2720
  TCP    127.0.0.1:58034        0.0.0.0:0              LISTENING       2720
  TCP    127.0.0.1:58034        127.0.0.1:63966        ESTABLISHED     2720
  TCP    127.0.0.1:60001        0.0.0.0:0              LISTENING       2720
  TCP    127.0.0.1:61028        0.0.0.0:0              LISTENING       2720
  TCP    127.0.0.1:61028        127.0.0.1:63997        ESTABLISHED     2720
  TCP    127.0.0.1:62029        0.0.0.0:0              LISTENING       2720
  TCP    127.0.0.1:62029        127.0.0.1:64028        ESTABLISHED     2720
  TCP    127.0.0.1:63030        0.0.0.0:0              LISTENING       2720
  TCP    127.0.0.1:64001        0.0.0.0:0              LISTENING       2720
  TCP    192.168.0.5:64233      108.177.15.188:5228    ESTABLISHED     2720
  TCP    192.168.0.5:64318      216.58.213.170:443     CLOSE_WAIT      2720
```
* Try the connect command with all adress in the 6XXXX range until `nox_adb.exe devices` works. [source](https://stackoverflow.com/questions/51214825/adb-cant-connect-to-nox)

### Install the game

Download the apk from internet (IE apkpure), and drop the apk inside nox. Run the game and check it works.

## [Root phone version] Install ADB.

If you rooted your phone, you should already have this but in case it's not the case : install the platform-tools. Open a command line and go inside bin directory where adb.exe is. Connect your phone on usb, type `adb devices` and it should show it. Phone should be rooted and dev option activated. Then use `adb connect` to connect to the phone 

## Checking frida connect to nox or the phone.

* Open a command line, and type `frida-ps -Uai`. It should show installed package, and UtaMacross : com.dena.a12024374
```
D:\NoxVM\Nox\bin>frida-ps -Uai
 PID  Name               Identifier
----  -----------------  -----------------------------
2698  Facebook           com.facebook.katana
4246  Galerie            com.android.gallery3d
4264  Google Play Store  com.android.vending
2252  Paramètres         com.android.settings
   -  Amaze              com.amaze.filemanager
   -  App Center         com.android.Calendar
   -  Appareil photo     com.android.camera2
   -  Fichiers           com.android.documentsui
   -  GoogleSign         com.pekall.fmradio
   -  Google Play Jeux   com.google.android.play.games
   -  Navigateur         com.android.browser
   -  Tutorials          com.android.calculator2
   -  歌マクロス              com.dena.a12024374
```
* We will need the frida-server file downloaded before. Go in the adb.exe or nox_adb.exe directory in a command line and type (replace adb by nox_adb as needed) :
```
adb root
adb push frida-server /data/local/tmp/
adb shell "chmod 755 /data/local/tmp/frida-server"
```
**Replace "frida-server" on the second line with the file location and name of the frida-server file downloaded and extracted.**

* Start the frida-server : `adb shell "/data/local/tmp/frida-server &"`. There should be no error, and the command line should not return (aka the program will run until you hit CTRL-C to stop it).
* Open a new command line and type `frida -U -f com.dena.a12024374`. The game should start on the emulator, and in the command line have :
```
C:\Windows\system32>frida -U --no-pause -f com.dena.a12024374
     ____
    / _  |   Frida 15.1.17 - A world-class dynamic instrumentation toolkit
   | (_| |
    > _  |   Commands:
   /_/ |_|       help      -> Displays the help system
   . . . .       object?   -> Display information about 'object'
   . . . .       exit/quit -> Exit
   . . . .
   . . . .   More info at https://frida.re/docs/home/
   . . . .
   . . . .   Connected to SM-N976N (id=127.0.0.1:62029)
Spawned `com.dena.a12024374`. Resuming main thread!
```

If you are here, everyting is ready. Next step will come later.
