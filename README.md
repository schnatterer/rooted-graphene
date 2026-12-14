rooted-graphene
===

GrapheneOS over the air updates (OTAs) patched with Magisk allowing for AVB and locked bootloader *and* root access.

Can be upgraded over the air using [Custota](https://github.com/chenxiaolong/Custota) and its own OTA server.  

Allows for switching between magisk and rootless via OTA upgrades.

> ⚠️ OS and root work in general. However, with upstream magisk zygisk does not (and [likely never will](https://github.com/topjohnwu/Magisk/pull/7606))
> work, leading to magisk being easily discovered by other apps and lots of banking apps not working.
> 
> As an alternative we offer [pixincreate's magisk](https://github.com/pixincreate/Magisk) that contains patches to make zygisk work. Before using it please note that this way you add another party to your supply chain that basically gains root acces to your device.
> 

See [below](#using-other-rooting-mechanisms) for more details and the reason why kernelsu cannot be integrated easily with this project.

**Index** :
* [Supported devices](#Supported-devices)
* [Installation](#Initial-installation-of-OS)

## Supported devices

See [here](https://github.com/rooted-graphene/ota/blob/main/.github/workflows/release-multiple.yaml).

I plan to support as many devices as the GitHub Action limit allows for as long as this project is useful to me.

If you would like to see more devices, add them via PR to the file mentioned above.  
Alternatively, it's easy to [set up your own builds](#setting-up-your-own-ota-builds), which also makes you the owner of the signing keys.

If this project is useful to you, please consider **[donating to GrapheneOS](https://grapheneos.org/donate)**. 

***Please note that rooted-graphene is not an official GrapheneOS project.***  

As they do most of the heavy lifting, I think they deserve every support they can get.

## Initial installation of OS

### Hints 
* Make sure the versions of the unpatched version initially installed and the one taken from this repo match.
* You might want to start with the version before the latest to try if OTA is working before initializing your device.
* Don't mix up **factory image** and OTA
* The following steps are basically the ones described at [avbroot](https://github.com/chenxiaolong/avbroot#initial-setup)
  using the `avb_pkmd.bin` from [this repo](https://github.com/rooted-graphene/ota/).

### Installation

⚠️ Please be aware that there is always some risk involved when flashing your device.  
Especially since the first `Device is corrupt. It can't be trusted` messages started appearing in [2025032500](https://github.com/schnatterer/rooted-graphene/issues/89).  
In relation to this error,
we heard [multiple](https://github.com/schnatterer/rooted-graphene/issues/96#issuecomment-3123443894) [reports](https://github.com/schnatterer/rooted-graphene/issues/96#issuecomment-3358048965) about hard bricks.  
The steps listed below should work around this issue, though.

Still, if flashing fails, [**don't switch the slot**](https://github.com/schnatterer/rooted-graphene/issues/96#issuecomment-3128121844).  
Read through the comments on [this issue](https://github.com/schnatterer/rooted-graphene/issues/96) or reach out for help.  
In case your device should refuse to boot, [this project](https://github.com/JoshuaDoes/tensor-usbdl/) might be helpful. 

Be careful!
I only provide this software.
You are using it at your own risk. You may also wish to read out [troubleshoot section](#troubleshoot)

#### Install GrapheneOS

##### Web Installer

Using the web installer is easier, but will always install the latest version. 
So it's not possible to verify if OTA upgrades work right away.

Use the [web installer](https://grapheneos.org/install/web) to install GrapheneOS:
* Write down the installed version, e.g. `Downloaded caiman-install-2024123000.zip release`.
* Stop at `Locking the bootloader` and close the browser. 
  We'll lock the bootloader later!

##### Manual install

Alternative method to Web installer.

Download [**factory image**](https://grapheneos.org/releases) and follow the [official instructions](https://grapheneos.org/install/cli)  to install GrapheneOS.

**When downloading the "Install zip", change the last digit in the URL from `0` to `1`!**

This way you get the [security-preview version](#173-sept-27-2025) right away and won't have to switch after installation.

e.g. from `https://releases.grapheneos.org/tegu-install-2025122500.zip`  
to `https://releases.grapheneos.org/tegu-install-2025122501.zip`

TLDR:

* Enable OEM unlocking
* Obtain latest `fastboot` (version >= 35.0.1, as earlier ones have issues with flashing dynamic partitions. GrapheneOS's [flash-all.sh](https://github.com/GrapheneOS/device_common/blob/1f5ba2671e4b04e3bd8899b3df2c5e30a894b35c/generate-factory-images-common.sh#L98) also enforces this)
* Unlock Bootloader:
  Enable usb debugging and execute `adb reboot bootloader`, or
  > The easiest approach is to reboot the device and begin holding the volume down button until it boots up into the bootloader interface.
   ```shell
   fastboot flashing unlock
   ```
* flash factory image

  ```shell
  bsdtar xvf DEVICE_NAME-factory-VERSION.zip # tar on windows and mac
  ./flash-all.sh # or .bat on windows
  ````
* Stop after that and reboot (leave bootloader unlocked)

#### Patch GrapheneOS with OTAs from this image

Once GrapheneOS is installed. 

* Download the [OTA from releases](https://github.com/rooted-graphene/ota/releases) with **the same version** (except `00` at the end is `01`, see [security-preview](#173-sept-27-2025)) that you just installed. 
* Obtain latest `fastboot`
* Install [avbroot](https://github.com/chenxiaolong/avbroot)
* Extract the partition images from the patched OTA that are different from the original.
    ```bash
    avbroot ota extract \
        --input /path/to/ota.zip.patched \
        --directory extracted \
        --fastboot
    ```
* Set this environment variable to match the extracted folder:

  For Linux/macOS:
  ```bash
  export ANDROID_PRODUCT_OUT=extracted
  ```

  For Windows (powershell):
  ```powershell
  $env:ANDROID_PRODUCT_OUT = "extracted"
  ```
  or (bat):
  ```bat
  set ANDROID_PRODUCT_OUT=extracted
  ```

* Flash the partitions using the command:
  ```bash
  fastboot flashall --skip-reboot
  ```
* Set up the custom AVB public key in the bootloader.
  (If you built your own OTA, use your `avb_pkmd.bin`.)
    ```bash
    fastboot reboot-bootloader
    fastboot erase avb_custom_key
    curl -s https://raw.githubusercontent.com/rooted-graphene/ota/refs/heads/main/avb_pkmd.bin > avb_pkmd.bin
    fastboot flash avb_custom_key avb_pkmd.bin
    ```
* Sideload the OTA  
  (to avoid `Device is corrupt. It can't be trusted` error)
   1. Run `fastboot reboot recovery` to get into recovery mode
   2. You should see an android icon lying down with the text "No command".  
      Hold the power button and press the volume up button a single time to get into the recovery GUI
   3. Use volume buttons to navigate to "Apply update from ADB" and select it with the power button
   4. Like the recovery prompt says, use  
      `adb sideload <path to ota zip>`  
       to sideload the OTA
      
       ⚠️ **Read the output on your phone carefully, if you see any mention of `ErrorCode::kPostInstallMountError`, or indeed any mention of an aborted install, do not proceed with the next steps. Rather, please follow the workaround steps mentioned in out [troubleshoot section](#device-is-corrupt-it-cant-be-trusted-message-at-boot), or to [this issue](https://github.com/schnatterer/rooted-graphene/issues/338#issue-5698397235) directly.** ⚠️
   6. After sideloading, select reboot to bootloader
* If you installed using the web installer (or installed manually without security-preview) start the device and switch to the security-preview version during the startup wizard.  
  Then return to the bootloader (e.g. by using the volume button).  
  See [anouncement](#173-sept-27-2025) and [#202](https://github.com/schnatterer/rooted-graphene/issues/202#issuecomment-3620623595) for details.  
* Lock the bootloader using the following command.
  This will trigger a data wipe again.
    ```bash
    fastboot flashing lock
    ```
* Confirm by pressing volume down and then power. Then reboot.
* Remember: **Do not disable `OEM unlocking`!** (to avoid [hard-bricking](https://github.com/chenxiaolong/avbroot/blob/v3.12.0/README.md#warnings-and-caveats))  
  That is, in Graphene's startup wizard, leave this box unticked 👇️  
  <img src="https://github.com/schnatterer/rooted-graphene/assets/1824962/6ef90b46-2070-4d08-80d4-5f4a0e749cbe" width="216" height="480" alt="Screenshot of GrapheneOS recommending to lock">  
  Note: The OTA contains [OEMUnlockOnBoot](https://github.com/chenxiaolong/OEMUnlockOnBoot), so OEM locking should be impossible.  
  Still, better safe than sorry, keep it unlocked.

#### Set up OTA updates

* [Disable System Updater app](https://github.com/chenxiaolong/avbroot#ota-updates) (or block its network access) from Settings -> Apps -> See all apps -> (three-dot menu) -> Show system -> (find "System Updater" app).
* Open Custota app and set the OTA server URL to point to this OTA server:
    * If you used the magisk OTA release : https://rooted-graphene.github.io/ota/magisk
    * If you used the pixincreate OTA release : https://rooted-graphene.github.io/ota/pixincreate
    * Else, for the non-root release, use : https://rooted-graphene.github.io/ota/rootless

Alternatively you could do updates manually via `adb sideload`:
* reboot the device and begin holding the volume down button until it boots up into the bootloader interface
* using volume buttons, toggle to recovery. Confirm by pressing power button
* If the screen is stuck at a `No command` message, press the volume up button once while holding down the power button.
* using volume buttons, toggle to `Apply update from ADB`. Confirm by pressing power button
* `adb sideload xyz.zip`
* See also [here](https://github.com/chenxiaolong/avbroot#updates).

## Switching between root and rootless

To remove root, you can change to the "rootless" flavor.

To do so, set the following URL in custota: https://rooted-graphene.github.io/ota/rootless/
And then upgrade.  
(if custota should tell you that you're on the latest version, you can force an upgrade by long pressing `Version` and 
then selecting `Allow reinstall`).

If you want to gain root again, just switch back to this URL in custota: https://rooted-graphene.github.io/ota/magisk/ or https://rooted-graphene.github.io/ota/pixincreate (for pixincreate's magisk fork).
And then upgrade.

## Magisk preinit strings

See [release-multiple.yaml](https://github.com/rooted-graphene/ota/blob/main/.github/workflows/release-multiple.yaml) for examples.

How to extract:

* Get boot.img either from factory image or from OTA via
  ```shell
     avbroot ota extract \
     --input /path/to/ota.zip \
     --directory . \
     --boot-only
  ```
* Install magisk, patch boot.img, look for this string in the output:  
  `Pre-init storage partition device ID: <name>`
* Alternatively, extract from the patched boot.img: 
  ```shell
  avbroot boot magisk-info \
  --image magisk_patched-*.img
  ```
* See also: https://github.com/chenxiaolong/avbroot/blob/master/README.md#magisk-preinit-device

## Setting up your own OTA builds

* Create your own keys `bash -c 'source rooted-ota.sh && generateKeys'` and store them in a dry and safe place.
* Fork the [ota repo](https://github.com/rooted-graphene/ota) and add the following Repository secrets (`https://github.com/$YOU/$YOUR_REPO/settings/secrets/actions`)
  * CERT_OTA_BASE64 (`base64 -w0 < ota.crt`)
  * KEY_AVB_BASE64 (`base64 -w0 < avb.key`)
  * KEY_OTA_BASE64 (`base64 -w0 < ota.key`)
  * PASSPHRASE_AVB (The passphrase for `avb.key`)
  * PASSPHRASE_OTA (The passphrase for `ota.key`)
* Uncomment or add your device(s) in `.github/workflows/release-multiple.yaml`
  See [Magisk preinit string](#magisk-preinit-strings).

This sets up a cron job that builds the latest version of GrapheneOS, nightly.

This way, you won't have too many maintenance efforts but own your own signing key!  
You can also add a 3rd-party-magisk package if you're willing to trust the authors
(see [Using other rooting mechanisms](#using-other-rooting-mechanisms)).

Alternatively, search the forks if someone maintains the device of your choice.    
Be aware that you would also have to trust them in addition to [me](https://github.com/schnatterer), [chenxiaolong](https://github.com/chenxiaolong) (the author of avbroot and Custota),
the authors of magisk, the authors of GrapheneOS, and the authors of the android open source project.

## Script

You can use the `rooted-ota.sh` script in this repo to create your own OTAs and run your own OTA server.

### Only create patched OTAs

```shell
# Generate keys
bash -c 'source rooted-ota.sh && generateKeys'

# Enter passphrases interactively
DEVICE_ID=oriole MAGISK_PREINIT_DEVICE='metadata' bash -c '. rooted-ota.sh && createRootedOta'  
 
# Enter passphrases via env (e.g. on CI)
  export PASSPHRASE_AVB=1
  export PASSPHRASE_OTA=1 
DEVICE_ID=oriole MAGISK_PREINIT_DEVICE='metadata' bash -c '. rooted-ota.sh && createRootedOta' 
```

For IDs see [grapheneos.org/releases](https://grapheneos.org/releases). For Magisk preinit see,e.g. [here](#magisk-preinit-strings).

### Upload patched OTAs as GH release and provide OTA server via GH pages

See GitHub actions for automating this:
* [release single device](.github/workflows/release-single.yaml)
* [release multiple devices](https://github.com/rooted-graphene/ota/blob/main/.github/workflows/release-multiple.yaml) regularly (using cron)

```shell
GITHUB_TOKEN=gh... \
GITHUB_REPO=schnatterer/rooted-graphene \
DEVICE_ID=oriole \
MAGISK_PREINIT_DEVICE=metadata \
bash -c '. rooted-ota.sh && createAndReleaseRootedOta'
```

### Using other rooting mechanisms

As [magisk does not seem a perfect match for GrapheneOS](https://github.com/topjohnwu/Magisk/pull/7606), you might be looking for alternatives.

I had a first go at [patching kernelsu](https://github.com/schnatterer/rooted-graphene/commit/201b6dc939ab3a202694fa892de6db2840e5c3d6) which booted but did not provide root.
Patching kernelsu is much more complex that patching magisk.
It might even be impossible to run GrapheneOS with it, without building GrapheneOS from scratch.
Also, some parts of kernelsu seem to be closed source, which feels suspicious and inappropriate for a tool with so much influence on your device.

Another alternative might be to use a version of magisk (like [the one maintained by pixincreate](https://github.com/pixincreate/Magisk)) that contains patches to make zygisk work.  
This still has some limitations, like [certain modules checking for magisk's signature won't work](https://github.com/schnatterer/rooted-graphene/commit/da0cd817c2665798df46df1aeb7caef9d98b79d0#r141746606).

This variant can be built as an additional `pixincreate` flavor, next to the regular `magisk` and `rootless` ones.  
It is disabled by default, so it is never silently forced on existing users. Enable it by setting `SKIP_PIXINCREATE=false`
(or the `skip-pixincreate` input in `release-single.yaml`). It requires `MAGISK_PREINIT_DEVICE` to be set, just like the regular magisk flavor,
and it reuses `MAGISK_VERSION`, since the fork uses the same tags as upstream magisk.
If you only want the `pixincreate` flavor, you can additionally set `SKIP_MAGISK=true`.

The resulting OTAs are published as a separate flavor, so in Custota you would point to the `pixincreate` path of your OTA server, e.g.
`https://rooted-graphene.github.io/ota/pixincreate`. As with the other flavors, you can switch between them via OTA updates.

> ⚠️ By using this flavor you also have to trust the authors of that fork, in addition to everyone listed above.
Another option [might be](https://github.com/schnatterer/rooted-graphene/pull/73#issuecomment-2666870886) Kitsune magisk.

In general, using [magisk and especially zygisk with Graphene seems to have the risk of breaking things with every new release](https://github.com/chenxiaolong/avbroot/issues/213#issuecomment-1986637884).  
It's good to have the rootless version as a fallback!

## Troubleshoot
####  'Device is corrupt. It can't be trusted' message at boot.
* Step 01: go back to a usable phone :
	* There have been multiple occurences of this error. And while it might indicate hard-brick, it can also be easily fixable.
	* Poweroff your phone by holding the powerkey and possibly volume down or up. 
	* Onced turned off, press and hold the power and volume down buttons until your phone boots into fastboot. If this doesn't work, try with volume down.
	* Once in fastboot, flash back the [stock Graphene OS](https://grapheneos.org/install/). Do *not* lock the bootloader.
	* Once the flash is finished, press your phone's power button to boot. If your phone boots up and arrives at the setup screen, you're good ! Otherwise, create an issue and reach out for help.
	* Should you not wish to try again, go back to fastboot, lock the bootloader, and call it a day.
* Step 02: try again
	* There are two working known methods to avoid this error :
		1.  Follow the [installation](#Installation) steps with the *rootless* variant, then switch to a rooted image through an OTA update (see the *Switching between root and rootless* section. I would suggest to keep the bootloader unlocked until you are on a working rooted image, and to lock it then. This might be longer, but involves less flashing and workarounds.
		2.  Follow the [installation](#Installation)  steps until here (included) :
    ```bash
    avbroot ota extract \
        --input /path/to/ota.zip.patched \
        --directory extracted \
        --fastboot
    ```
		  Then proceed to execute the following commands :
```
avbroot ota extract --input <patched-ota.zip> --directory extracted --all

fastboot flashall --skip-reboot

fastboot flash product      extracted/product.img
fastboot flash vendor       extracted/vendor.img
fastboot flash system_ext   extracted/system_ext.img
fastboot flash system_dlkm  extracted/system_dlkm.img
fastboot flash vendor_dlkm  extracted/vendor_dlkm.img

fastboot reboot bootloader
fastboot flash avb_custom_key avb_pkmd.bin
fastboot flash vbmeta extracted/vbmeta.img      # signed, verity ON
fastboot reboot
```
Thanks to @david568303 for this solution.

#### The flash worked, but the Magisk shortcut doesn't work
* If you are on the pixincreate image :
	Go [here](https://github.com/pixincreate/Magisk), download the magisk apk matching the version in the image (eg: for `
blazer-2026102101-e5c001a-pixincreate-v30.7.zip`, download Magisk v30.7).
* If you are on the magisk image, follow the steps above but from the official [magisk repo](https://github.com/topjohnwu/Magisk)

⚠️Do **not** proceed to install root *from* magisk through direct install. You should rather be welcomed with a « Reboot required to complete setup » type message, and nothing else. Using direct install leads to a « No valid operating system installed » boot error. If you do not see this message, you may want to try and reboot anyway, but you most likely will need to follow the [installation](#Installation) steps again.

#### `No valid operating system installed` boot error
 * Poweroff your phone by holding the powerkey and possibly volume down or up. 
	* Onced turned off, press and hold the power and volume down buttons until your phone boots into fastboot. If this doesn't work, try with volume down.
	* You now need to flash the OS again. I have only ever tried to flash bavk Graphene OS and then root. Perhaps reflashing the rooted files works just as well, but I do not know.
	
## Development
```bash
# DEBUG some parts of the script interactively
DEBUG=1 bash --init-file rooted-ota.sh
# Test loading secrets from env
PASSPHRASE_AVB=1 PASSPHRASE_OTA=1 bash -c '. rooted-ota.sh && key2base64 && KEY_AVB=doesnotexist createAndReleaseRootedOta'        

# Avoid having to download OTA all over again: SKIP_CLEANUP=true or:
mkdir -p .tmp && ln -s $PWD/shiba-ota_update-2023121200.zip .tmp/shiba-ota_update-2023121200.zip

# Test only patching
  export PASSPHRASE_AVB=x PASSPHRASE_OTA=y
SKIP_CLEANUP=true DEVICE_ID=oriole MAGISK_PREINIT_DEVICE='metadata' bash -c '. rooted-ota.sh && createRootedOta'

# Test only releasing
  GITHUB_TOKEN=gh... \
 DEBUG=true \
GITHUB_REPO=schnatterer/rooted-graphene \
OTA_VERSION=2025021100 \
RELEASE_ID='' \
  bash -c '. rooted-ota.sh && releaseOta'
# Test only GH pages deployment
GITHUB_REPO=schnatterer/rooted-graphene \
DEVICE_ID=oriole \
MAGISK_PREINIT_DEVICE=metadata \
  bash -c '. rooted-ota.sh && findLatestVersion && checkBuildNecessary && createOtaServerData && uploadOtaServerData'


# e2e test
  GITHUB_TOKEN=gh... \
GITHUB_REPO=schnatterer/rooted-graphene \
DEVICE_ID=oriole \
MAGISK_PREINIT_DEVICE=metadata \
SKIP_CLEANUP=true \
DEBUG=1 \
  bash -c '. rooted-ota.sh && createAndReleaseRootedOta'
```

## Notable changelog

These are only changes related to rooted-graphene, not GrapheneOS itself.  
See [grapheneos.org/releases](https://grapheneos.org/releases) for that.

### [#173](https://github.com/schnatterer/rooted-graphene/pull/173), Sept 27, 2025
Rooted-graphene opts-in to use the `stable-security-preview`.

Basically, this gets us security fixes a lot faster at the cost of patches not being open source at the moment of release.

The fact that rooted-graphene is patched into the original OTA binaries and not built from source makes this possible.
If you prefer staying with `stable` you can easily [set up your own builds](#setting-up-your-own-ota-builds) and set 
`OTA_CHANNEL` to `stable`.

More info: 
> We're allowed to provide an early release with these patches and to list the CVEs but must wait until the embargo ends to publish sources or details on the patches.
> The positive side is that we can now provide patches to people who truly need them without even the previous 1 month embargo delay.
https://grapheneos.org/releases#2025092500

> We do consider the security previews to be the normal and recommended choice.
https://grapheneos.social/@GrapheneOS/115272851393143127

### [#141](https://github.com/schnatterer/rooted-graphene/pull/141), July 10, 2025

Upgrade to Custota 5.12, which contained a major regression where settings did not get migrated properly and got reset.
Unfortunately, you will have to set the OTA URL again, to get the next update.

[Fixed with Custota 5.13](https://github.com/chenxiaolong/Custota/blob/v5.13/CHANGELOG.md), 6dc6c4f on July 18, 2025.

> * Updating to this version will automatically restore the old settings without any manual intervention
> * If noticed your settings get reset in 5.12 and already reconfigured the app, your new settings will not be touched.

### [#114](https://github.com/schnatterer/rooted-graphene/pull/114), May 22, 2025

Upgrades to magisk 29. 

There seems to be a bug that can occur with magisk updates and avbroot.

[chenxiaolong/avbroot#455 (comment)](https://github.com/chenxiaolong/avbroot/issues/455#issuecomment-2955973508) 

contains some approaches to troubleshooting.
This worked for me (at the expense of resetting Magisk's settings);
```bash
su -c 'rm -r /data/adb/magisk* && reboot'
```

See also [rooted-graphene#5](https://github.com/rooted-graphene/ota/issues/5).

### 2025032500

The OTA builds moved into a separate GitHub organization to get full GitHub action minutes budget.  
With this, it is possible to add support for [devices discontinued lately](#2025030200) again 🥳.

> ⚠️ You need to change the OTA server url in custota app to either  
> https://rooted-graphene.github.io/ota/magisk  
> or  
> https://rooted-graphene.github.io/ota/rootless

Note that the old URL https://schnatterer.github.io/rooted-graphene/ will no longer receive new OTAs soon.

Some more details:
* A GitHub organization has 2000 free GitHub Action Minutes per month.
* Each device build takes 10 Minutes.
* There are about 4 stable releases per month.
* The budget should last for the current devices and even provide room to support more 🥳  

### 2025030200

* Discontinued some devices (Pixel 8 Pro (husky), Pixel 8 (shiba), Pixel 6a (bluejay)), because the amount of GitHub actions minutes required for 
  maintaining that many devices exceed my spending limit.  
  Please fork this repo and build your own OTAs (see [Supported Devices](#supported-devices)).  
  ![image](https://github.com/user-attachments/assets/11cf8fe9-b846-4979-8d7c-723408681354)
* Switch from custota signature file version 1 to 2 (introduced with [custota 5](https://github.com/chenxiaolong/Custota/blob/v5.0/CHANGELOG.md) in october 2024)
* If you're using custoa magisk module version < 5, please upgrade.  
  Even better: Delete custota magisk module, because it is now packaged in the OTA.

### 2025021100
* Start shipping custota app with OTA
* This allows for OTA updates even when rootless and relieves you of the burden to keep the magisk module up to date.  
  Starting with the next version, this will allow you to switch root and off by installing OTA updates!
* In the `-magisk` flavor of rooted-graphene, the custota magisk module should be automatically disabled 
  on start. You can safely remove it. Custota is now a system app.
* In the `-rootless` flavor the custota should be new, so no problems.  
  Except when you had it installed as magisk module before (using the `-magisk` flavor).  
  Then you should `adb sideload` the  `-magisk` first. Then custota should work as a system app.
  Then you should be able to switch to `-rootless` with custota working.
  Here are some troubleshooting tipps.
  * test, if an upgrading works by long pressing `Version` in custota and then selecting `Allow reinstall`.  
    This way you can also switch from `-magisk` to `-rootless` (and back if everything works as planned).
  * you might have to change ownership or delete these files:
    * `/sdcard/Android/data/com.chiller3.custota/`
    * `/data/ota_packagecare_map.pb`
  * If you no longer have root, you can always delete modules using `adb`, see [#82](https://github.com/schnatterer/rooted-graphene/issues/82).

## References, Inspiration
https://github.com/MuratovAS/grapheneos-magisk/blob/main/docker/Dockerfile

https://xdaforums.com/t/guide-to-lock-bootloader-while-using-rooted-otaos-magisk-root.4510295/
