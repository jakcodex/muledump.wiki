> _For OCL v1 see the [previous article](https://github.com/jakcodex/muledump/wiki/One-Click-Login-v1)_.

### Note: Windows and email users only! Sorry everyone else :(

One Click Login version 2 is available as of Muledump 9.6.0.

One Click Login Exalt is available as of Muledump 9.6.5.

* **[Install](#install-one-click-login)**   
* **[Update](#update-one-click-login)**  
* **[Uninstall](#uninstall-one-click-login)**  
* **[Upgrade to OCL Exalt](#upgrade-to-ocl-exalt)**
* **[Features and Usage](#features-and-usage)**

One Click Login allows you to login to any email-based ROTMG mule from Muledump with one click. You can rapidly launch multiple accounts at the same time.

Supported modes are Exalt, Browser, and Flash Projector. You can create custom profiles to load any client, Flash Projector exe, or game host that you want.

#### Warning: OCL Exalt does not support browser or Flash modes.

Exalt users should install the ocl-exalt.au3 program.

Browser and Flash Projector users should install the mulelogin.au3 program.

# Install One Click Login

### Install [AutoIt](http://www.autoitscript.com/site/autoit/downloads/) ([direct download](https://www.autoitscript.com/cgi-bin/getfile.pl?autoit3/autoit-v3-setup.exe))  

### Run the One Click Login Installer (Exalt)

1. **Muledump Local** - The file is located at `/lib/ocl-exalt.au3` in the Muledump folder.
1. **Muledump Online** - Right click and "Save link as..." [here](https://raw.githubusercontent.com/jakcodex/muledump/master/lib/ocl-exalt.au3).  
1. Once the file is located, run it with AutoIt to install One Click Login.

### Run the One Click Login installer (Browser or Flash)

1. **Muledump Local** - The file is located at `/lib/mulelogin.au3` in the Muledump folder.  
1. **Muledump Online** - Right click and "Save link as..." [here](https://raw.githubusercontent.com/jakcodex/muledump/master/lib/mulelogin.au3).  
1. Once the file is located, run it with AutoIt to install One Click Login.

### Enable One Click Login in Muledump

1. Click **Setup** > **One Click Login** > Change **One Click Login Enabled** to `Yes`
      
   Example  
   ![One Click Login Manager](https://i.imgur.com/Hs23qCB.png)

### Exalt Mode Users

Exalt needs to be set to default. 

Path needs to be set to the full path to your `Rotmg Exalt.exe` file. Typically it can be found here (change the path to your username):

`C:\Users\YourUser\Documents\RealmOfTheMadGod\Production\RotMG Exalt.exe`

### Browser Mode Users

If you plan to launch the game in the browser then you're all set! One Click Login should now be working.

You can stop here or skip ahead to [Features and Usage](#features-and-usage).

### Flash Projector Mode Users

If you plan to launch the game using Flash Projector then you need to configure the following: 

1. Click on the Flash Projector profile in the right column  
1. Change **Is Default** to `Yes`  
1. Change **Path** to the path of your Flash Projector executable  
   * You can download Flash Projector from [Adobe's website](https://www.adobe.com/support/flashplayer/debug_downloads.html)  
   * Example Flash Projector Path: `C:\Users\You\Downloads\flashplayer_32_sa.exe`  
1. Optional: The **Game Client** path should point to the SWF you wish to load.  
   * The default value uses the official ROTMG game client.  
   * Testing accounts that use this value will automatically be switched to the appropriate testing server.  

   Example  
   ![Flash Projector Configuration Example](https://i.imgur.com/mVdhMTt.png)

You can stop here or skip ahead to [Features and Usage](#features-and-usage).

# Update One Click Login Exalt

1. **Muledump Local**: Rerun the install file located at `/lib/ocl-exalt.au3` in the Muledump folder.  
1. **Muledump Online**: Right click and "Save link as..." [here](https://raw.githubusercontent.com/jakcodex/muledump/master/lib/ocl-exalt.au3) and rerun it with AutoIt.  
1. When prompted choose the "Reinstall Option".

   Example  
   ![One Click Login Reinstall Option](https://i.imgur.com/BhTAzSZ.png)

# Update One Click Login (Browser or Flash)

1. **Muledump Local**: Rerun the install file located at `/lib/mulelogin.au3` in the Muledump folder.  
1. **Muledump Online**: Right click and "Save link as..." [here](https://raw.githubusercontent.com/jakcodex/muledump/master/lib/mulelogin.au3) and rerun it with AutoIt.  
1. When prompted choose the "Reinstall Option".

   Example  
   ![One Click Login Reinstall Option](https://i.imgur.com/BhTAzSZ.png)

# Uninstall One Click Login

1. Run any copy of mulelogin.au3 or ocl-exalt.au3 and choose the Uninstall option.

   Example  
   ![One Click Login Uninstall Option](https://i.imgur.com/bpG2TsM.png)

# Upgrade to OCL Exalt

1. Download the latest `ocl-exalt.au3` script from above and run it.
1. Choose the reinstall option when prompted.
1. Exalt mode is now enabled; browser and flash modes are no longer available.

# Features and Usage

1. Login to any email-based ROTMG account with a single click.  
1. Configured entirely inside Muledump; no editing files yourself.  
1. Profiles allow you to create custom configurations to customize One Click Login.  
1. Mules can be assigned to specific profiles.  
1. Testing server accounts are fully supported.  
1. Testing server mule's assigned a custom OCL profile that uses `www.realmofthemadgod.com` will automatically adjust to the testing server. 