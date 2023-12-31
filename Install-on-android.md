# Requirement

* The game data dump with android and db directories. You can download it here :
  * Google drive : https://drive.google.com/file/d/1DkJTZTH7w4zVNdJGkZZZeSwrPAi-MqTx/view?usp=drive_link
  * Torrent : https://www.xele.org/UMO_ZipFiles.torrent
* **Android** : a phone compatible with Arm7 apk. Some emulator or x86 phone can possibly run it too if they use libhoudini.

# Installation

* Install the apk on your phone. Could require allowing the install of untrusted apk.

Thn for the data, use one of this method.

## Method 1 (faster and easier)
* Extract and copy the data & mx directories directly on your phone under the directory Android/data/com.UtaMacrossOffline.UtaMacrossOffline/files/
![image](https://github.com/Xele02/UMO/assets/2817631/1219fe8c-7c7a-43b6-b742-402a7c24aac4)

## Method 2 (If you can't access directly to theandroid directory)

* Download one zip of the UMOServer (linux or windows) from the release page.
* Extract the game data dump UtaMacrossDataArchive.zip.
* Extract UtaMacrossDataArchivePCPatch.zip (from https://drive.google.com/file/d/1AVh205ldMWKijHWwbE-M1FN8d0kg0w-6/view?usp=drive_link) an copy the db directory into the data directory of the game datadump, so you have android and db directory like that : 

![image](https://github.com/Xele02/UMO/assets/2817631/1035d499-624c-4f00-809b-51f3ed9a363d)
* Run the game, the first time, it will need to download the game datas. Whenever it is the case, a popup will open telling you to run the server on a pc on the local network. To do so :
  * Run the UMO Server executabe.
  * In the input box on top, copy the path where you put the original game data (the directory containing android & db directory)
  * Press Start Server. On windows, accept the firewall security. (Server use port 8000, server discovery by broadcast use port 8001).

![image](https://github.com/Xele02/UMO/assets/2817631/b48f62f3-de5b-4493-b2e5-3bc2c8d1ee15)

  * The log should display it is ready.
  * The phone should auto-detect the server running and download the data. Once in the main menu, you can close the server. **The phone and the server should be on the same local network**.
  * If the game don't find the server, it the cancel button and enter the local IP of the PC running the server.
  * The game can freeze during download, just restart it.

# UMO settings / event start

Settings and starting event can be done from the config popup. It is accessible from the pad button in the title screen. ![Capture d’écran du 2023-11-11 11-19-58](https://github.com/Xele02/UMO/assets/2817631/51f02e44-7712-400b-8ac7-4862b38952c5)

# Troubleshooting :
* It's possible the game crash or stuff can be wrongly displayed because there was an error when downloading the file. If you use the encrypted version of the data, you can force a recheck of the files by clicking on the gamepad icon the the start menu, selecting the option to force recheck and start the game. It will recheck all files (take a long time). If you use the decrypted version of the data, for now all the files will be redownloaded. This is because the game expect the crypted data for comparing data for now, this will be fixed at a later time.
