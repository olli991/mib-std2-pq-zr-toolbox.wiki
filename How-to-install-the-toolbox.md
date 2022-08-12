In this guide we want to show you a detailed instruction on how to install the Toolbox.

### Content
1. [Downloading the Toolbox](https://github.com/olli991/mib-std2-pq-zr-toolbox/wiki/How-to-install-the-toolbox#1-downloading-the-toolbox)
2. [Installation via SD card / flashdrive](https://github.com/olli991/mib-std2-pq-zr-toolbox/wiki/How-to-install-the-toolbox#2-installing-the-toolbox-via-sd-card--flashdrive)
3. [Installation via eMMC](https://github.com/olli991/mib-std2-pq-zr-toolbox/wiki/How-to-install-the-toolbox#3-installation-via-emmc)
4. [Installation via console/telnet](https://github.com/olli991/mib-std2-pq-zr-toolbox/wiki/How-to-install-the-toolbox#4-installation-via-consoletelnet)
5. [Accessing the Toolbox](https://github.com/olli991/mib-std2-pq-zr-toolbox/wiki/How-to-install-the-toolbox#5-accessing-the-toolbox)

***

## 1. Downloading the Toolbox
There are two ways of downloading the Toolbox!


### 1.1 Downloading the latest published release
Releases are builds which contain every change up to the date of the release. New stuff can only be added by releasing a new build / release.
Release are most likely tested and are working builds.
You can find the latest release on the right side of the repo:
![image](https://user-images.githubusercontent.com/55631413/183262425-eb70cf6e-50c5-4f0e-b8a5-d5027008b78a.png)

Download it by clicking on the ZIP:<br>
![image](https://user-images.githubusercontent.com/55631413/184179662-ac0feb39-5da6-4fb1-9e20-914b922eb402.png)


### 1.2 Downloading the master branch with all changes to the current date
You can always "clone" the master branch of the repo. This way you can get changes that are made in between releases and don't have to wait on the next release. It can contain bugs!
To download the latest copy of the master branch, open the folowing menu and download it as ZIP:<br>
![image](https://user-images.githubusercontent.com/55631413/183262516-2ec3a30c-a4a7-4840-badc-51ace5d7a644.png)



## 2. Installing the toolbox via SD card / flashdrive
**Additional info**
If you're owning the following systems **with navigation**, then you can just install the toolbox via SD.
- VW Discover Media with navigation
- Skoda Amundsen with navigation
- Seat System with navigation*

_*SD installation on Seat units with firmware 05xx or VW above 06xx is not possible! Addition info can be read [HERE](https://mibwiki.one/doc/fw-patch-overview-newest-available-fw-online-approvalsd-patch-possibility-lp6tfDSrpl)_


### 2.1 Unpack the content of the ZIP onto SD card / flashdrive
Unpack everything onto a clean SD card / flashdrive. The root should look like this:<br>
![image](https://user-images.githubusercontent.com/55631413/183262613-a6b0576c-8374-4334-9fef-6b964d64b4ba.png)


### 2.2 Installing the toolbox
Go into Servicemenu by longpressing the `Menu` button on your unit.

It will kinda look like this (depending on your brand):<br>
![MST2-Service Menu](https://user-images.githubusercontent.com/55631413/184170245-2b82543a-593e-4179-95e0-0d21e7e0291a.png)

Click on `Software update/versions` and search for the `Update` button:<br>
![MST2-Software Info Screen](https://user-images.githubusercontent.com/55631413/184170416-f886a2d7-886f-461e-b3fd-1a14a01f51d1.png)

After that choose `SD card` or `USB`, usually it's not greyed out:<br>
![MST2-Software Update 1](https://user-images.githubusercontent.com/55631413/184170460-35816fac-a5b8-4c10-b536-3009f9d91708.png)

Choose the release `MIBStd2_Online_Approval` and you'll get a list of all updated modules next.<br>
![MST2-Software Update 2](https://user-images.githubusercontent.com/55631413/184170523-2d504128-2713-47b1-a838-360d6af8566d.png)<br>
![MST2-Software Update 3](https://user-images.githubusercontent.com/55631413/184170635-4937c520-2c0a-4cf0-ab56-50f349777119.png)

Hit `Start` and the installation will start. The unit will reboot several times!



## 3. Installation via eMMC
This part is about to be written. WIP
https://www.drive2.ru/l/600490854880126611/
https://www.drive2.ru/l/580634774394112538/
https://www.drive2.ru/l/568134976453739872/


## 4. Installation via console/telnet
This method is only possible if you've activated the console / telnet before. 
Read more about that HERE.


### 4.1 Unpack the content of the ZIP onto SD card / flashdrive
Unpack everything onto a clean SD card / flashdrive. The root of your SD card / flashdrive should look like this:<br>
![image](https://user-images.githubusercontent.com/55631413/183262613-a6b0576c-8374-4334-9fef-6b964d64b4ba.png)


### (Optional) 4.2 Removing metainfo.txt
Remove `metainfo2.txt` from the root of the SD card / flashdrive so that when you insert a SD card / flashdrive into the unit, the annoying endless reading indicator does not appear.


### 4.3 Connecting to your unit via console
There are two ways to connect to your unit, [UART](https://github.com/olli991/mib-std2-pq-zr-toolbox/wiki/How-to-install-the-toolbox#431-connecting-via-uart) or via USB and [D-LINK](https://github.com/olli991/mib-std2-pq-zr-toolbox/wiki/How-to-install-the-toolbox#432-connection-via-d-link-and-telnet).

#### 4.3.1 Connecting via UART
Connect your UART dongle to the unit and to your USB and open the device manager to find out on which COM port it is:<br>
![UART-Connection](https://user-images.githubusercontent.com/55631413/184330431-18d0e042-8b7d-41e7-a14b-56a5145217fc.png)<br>
![UART-Device Manager](https://user-images.githubusercontent.com/55631413/184188619-3f65f268-643b-4496-b0ce-93b465c1691a.png)

Open up Putty or the tool of your desire and enter the `COM` port.
Change the speed to `115200`.
Choose connection type `Serial` and `Telnet`.<br>
![UART-Putty settings](https://user-images.githubusercontent.com/55631413/184189072-04ea3a66-8c6c-452f-8d79-d1f618a9e022.png)

After that click on `Open` at the bottom.

If you connected everything correctly you'll be greeted by the console.<br>
![UART-Console 1](https://user-images.githubusercontent.com/55631413/184330913-dc8dc577-0b4c-402a-9b50-2e5701c3b049.jpg)<br>
![UART-Console 2](https://user-images.githubusercontent.com/55631413/184330940-903b2c0d-88a0-423d-8083-bbcaa49113ba.jpg)<br>
_Pictures by [VadimSK](https://www.drive2.com/users/vadimsk/)_


#### 4.3.2 Connection via D-LINK and Telnet
Plug in the D-Link into the USB port of the unit and connect it to your computer via a network cable.

Go into your computer's network adapter settings and change the IPv4 of your network card:<br>
![DLINK-Network settings 1](https://user-images.githubusercontent.com/55631413/184198561-7d3ac248-1f03-4ffa-8210-124a81295b20.png)<br>
![DLINK-Network settings 2](https://user-images.githubusercontent.com/55631413/184198592-a21e9fb9-c920-42c7-a3f7-cff0cb4a82f9.png)

Open Putty or something else and enter the following details:
- IP `192.168.1.4`
- Port `23`
- Connection type: `Other` and `Telnet`<br>
![DLINK-Putty settings](https://user-images.githubusercontent.com/55631413/184198943-5d7f3fb1-306f-4708-a4a5-5ffb1513ad3e.png)

After that click on `Open` at the bottom.

You will be greeted by the consol login promt:<br>
![DLINK-Terminal 1](https://user-images.githubusercontent.com/55631413/184199905-26709ad8-1fac-4a1a-a308-aecea5d4e04f.png)

Enter login: `root` and Password: `root` and hit enter afterwards. If you see `imx6:/#` you're successfully connected:<br>
![DLINK-Terminal 2](https://user-images.githubusercontent.com/55631413/184200548-4de9448a-b6bd-467f-a8b3-b23b4e1e8344.png)


### 4.4 Inserting SD card / flashdrive and start installation
After you're successfully connected to your unit insert your SD card / flashdrive into the unit. It's recommended to disconnect all other SD cards or flashdrives!

#### (Optional) 4.4.1 Find the mount of the SD card / flashdrive
Enter the `mount` command to find out on which path your SD card / flashdrive is actually mounted.
Usually it's mounted like the following but it can differ in some rare circumstances:
- SD1 `/media/mp000`
- SD2 `/media/mp001`
- USB1 `/media/mp002`
- ...

#### 4.4.2 Installing the Toolbox via console
Enter the following command to start the installation. Change this command to the fitting mount of your SD card / flashdrive:
`ksh /media/mp000/install.sh`

You'll get this:<br>
![Terminal-Installation](https://user-images.githubusercontent.com/55631413/184207551-cfcffa56-646e-42c9-b8a1-4c95c2de1a26.png)<br>
_Pictures by [VadimSK](https://www.drive2.com/users/vadimsk/)_



## 5. Accessing the Toolbox
You've installed the Toolbox successfully and now want to access it?


### 5.1 Activate Developer Mode / Engineering Mode of the unit
The Toolbox is located inside the Green Menu. This menu is only accessable if your unit is in Developer / Engineering Mode.
To activate this mode you need some kind of diagnostic software like OBD11, VCDS, VCP,...
- Open the control module `5F`
- Head into the `Adaptation channels`
- Search for `Developer mode` and switch it to `active`*

_*With OBD11 it should just work like this. With VCDS you need to authorize yourself beforehand with `S12345`. In VCP you need to change the session to `Engineer Mode` and authorize yourself with the code `20103`._


### 5.2 Accessing the Green Menu and the Toolbox
If you managed to active Devmode on the Unit you'll have an additional entry in the `Service Menu` called `Testmode`:<br>
![MST2-Testmode](https://user-images.githubusercontent.com/55631413/184176280-bc584fb4-c522-4d1e-9674-60d8e1a3eca3.png)

In the `Testmode` menu you'll find the `Green Engineering Menu` option:<br>
![MST2-Testmode-GEM](https://user-images.githubusercontent.com/55631413/184176604-c4c045cf-4668-4856-b407-7d67664429b6.png)

After opening this you'll be greeted by the GEM (Green Engineering Menu). If your installation went successfully you'll now find the entry `mibstd2_toolbox` in this menu:<br>
![MST2-GEM](https://user-images.githubusercontent.com/55631413/184176928-19107f35-0cde-47ce-b127-3d79f9c6d7d0.png)

Opening this entry you'll be finally inside the Toolbox:<br>
![MST2-GEM-Toolbox](https://user-images.githubusercontent.com/55631413/184177120-017a48c9-5bc2-4846-a69c-c193d1ce4352.png)