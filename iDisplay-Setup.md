# Overview

The Klogskabet screen modules are build around an Outform 15.6” iDisplay, which is essentially a large Android tablet. From brand new they require some setup and configuration.

# Initial iDisplay setup

When booting up an iDisplay for the first time (i.e. when plugging it in), it’ll run an app called PulsePlayer (manufacturer’s add-on), which will display some example commercial video.

1. Exit this video by pressing the *Back* button on the back of the iDisplay.
2. You should get a password prompt, and the default password should be displayed under it (typically it’s `11223344`). Use code that to get out of video mode, and into Pulse Player’s settings panel.
3. In PulsePlayer’s settings, turn *Auto start Pulse Player* to **OFF.**
4. Tap *Exit Pulse Player* to get to the home screen.

# Configure WiFi, sound, and screen orientation
1. Open the *Settings* app, and go to *WiFi* to connect the iDisplay to a network (if the iDisplay is connected via Ethernet and DHCP, you can skip this step).
2. Go to *Sound*
  1. turn *Touch sounds* **OFF.**
3. Go to *Accessibility*
  1. Tap *Cancel* if asked to install a screen reader.
  2. Make sure the iDisplay is in the correct orientation (landscape with the camera on top).
  3. Turn *Auto-rotate screen* **OFF.**

# Install Firefox

Firefox should be installed using the *ApkInstaller* app that’s built into the iDisplay. It should *not* be installed via Play Store, since that can make it auto-update, and possibly break things unexpectedly.

The Firefox version that’s been used for developing and testing Klogskabet is version 57.0.1 (fennec) can be found [here](https://ftp.mozilla.org/pub/mobile/releases/57.0.1/android-api-16/multi/fennec-57.0.1.multi.android-arm.apk)

Later versions might work just as well, but these have not been tested.

1. Download the .apk file from the URL above.
2. Put the .apk on a USB drive.
3. Plug the USB drive into the iDisplay, and open the *ApkInstaller* app.
4. Choose *Install*, then *USB Memory.* On the right hand side of the screen, you should see the .apk-file you put on the drive (and anything else on the drive).
5. Tap the .apk file in the list, and tap *Install* when prompted.

**Note:** If the *ApkInstaller* app doesn’t list anything, try using the *Back* button to exit the app, and start it again (sometimes the iDisplay needs a bit of time to read the USB). Also, check that the USB’s format is readable by the iDisplay (the FAT format should be fine).

# Configure Firefox
1. When you first start Firefox, you’ll get a few welcome screens promoting various features. Tap *Next* through these, and tap *Start browsing* if asked to add an account/log in to Firefox.
2. Tap the menu icon (three vertical dots), and choose *Settings*.
3. Under the *Privacy* section make the following changes:
    1. *Remember logins*: **OFF.**
    2. *Telemetry*: **OFF.**
    3. *Crash Reporter*: **OFF.**
    4. *Mozilla Location Service*: **OFF.**
    5. *Firefox Health Report*: **OFF.**
4. Last thing in the *Privacy* section is to turn *Clear private data on exit* **ON**. When turned on, the options in the pop-up dialog should be set as follows:
    1. *Open tabs*: **CHECKED.**
    2. *Browsing history*: **CHECKED.**
    3. *Search history*: **CHECKED.**
    4. *Downloads*: **CHECKED.**
    5. *Form history*: **CHECKED.**
    6. *Cookies & active logins*: LEAVE UNCHECKED.  
        (The name of this option is misleading, as it also applies to the JavaScript `localStorage` API, which is neither cookies or logins, but which is necessary for the Klogskabet software to function.)
    7. *Cache*: LEAVE UNCHECKED.
    8. *Offline website data*: LEAVE UNCHECKED.
    9. *Site settings*: LEAVE UNCHECKED.
    10. *Synced tabs*: **CHECKED.**
    11. *Saved logins*: **CHECKED.**
5. Tap the *Set* button to save the settings.
6. Go to the *Advanced* section, and turn *Restore tabs* **OFF.**
7. Make sure *Show web fonts* is ON.
8. Go to the *General* section.
    1. Tap *Set a Homepage* and set it to ***Custom*** and enter this address:  
         **`http://klogskabet.yoke.dk/system/screenmodule/`** (the trailing forward slash is required!)
    2. Tap *Top Sites* and set it to ***Hide***. Also, turn **OFF** all the options under *Additional content.*
    3. Tap *History* and set it to ***Hide.***
9. Tap the back arrow in the upper left corner to get out the settings.
10. Enter the following address in Firefox, which gives access to under-the-hood settings:  
    **`about:config`** (don’t write “http://” or anything).
11. Tap the star icon to create a bookmark for this page, just in case.
12. Use the search function to find the following configuration values, and set them as described:
    1. `browser.triple_click_selects_paragraph` toggle to **FALSE.**
    2. `browser.ui.selection.distance` set to **0 (zero).**
    3. `dom.select_events.enabled` toggle to **FALSE.**
    4. `dom.select_events.textcontrols.enabled` toggle to **FALSE.**
    5. `full-screen-api.allow-trusted-requests-only` toggle to **FALSE** (this one is very important!).
    6. `full-screen-api.unprefix.enabled` toggle to **TRUE.**
    7. `gestures.enable_single_finger_input` toggle to **FALSE.**
    8. `layout.animation.prerender.viewport-ratio-limit-x` set to **2.0.**
13. Finally, from the menu, select *Quit* to ensure Firefox saves the settings. (Note the *Quit* menu item only appears if *Clear private data on exit* is turned on.)

Open up Firefox, and verify that it:

1. Loads the home page you set (which will just be gray and show “Device not configured”) on startup.
2. Enters full-screen automatically after a few seconds.

Use the unlock gesture (4-finger touch) described in the Service Manual, and use the code `0000` to exit full screen, and quit Firefox via the menu.

# Install Auto Start

For this next part, you’ll temporarily need to use a Google account, such as a Gmail address. However, this is only to install, and the account can be removed from the device afterward.

1. Open the *Play Store* app.
2. It’ll ask you to sign in, so sign in with your email and password. You’ll probably be asked to agree to terms of service, privacy policy, etc..
3. On the *Google services* screen, **UNCHECK all options**.
4. On the *Set up payment info* screen simply tap **Not now** (lower left corner).
5. You’ll be asked again to agree to Google’s terms of service. **Uncheck** the *Keep me up to date* checkbox, but otherwise tap **Accept**. (You will still receive an email from Google, saying a device has been connected to your account.)
6. Search for the phrase **`auto start no root`**. You should find an app called **AutoStart - No root** from Guro Labs. Its icon looks like this: 
   
   [[/images/screen/autostart.png|AutoStart icon]]

7. Tap it, and install it.
8. Before exiting *Play Store*, tap the menu icon (vertical dots) and **UNCHECK** *Auto-update.*
9. Exit the *Play Store* by pressing the *Back* button on the back of the iDisplay.

## Removing the Google account

WIth the *Auto Start* app installed, the iDisplay no longer needs to be linked to a Google account.

1. Open the *Settings* app.
2. Under the *Accounts* heading, tap the account that’s now there (likely named *Google*).
3. On the right side of the screen, tap the email address to view details for that account.
4. Tap the menu (three vertical dots in the upper right), and choose *Remove account.*
5. Tap the dialog to confirm that you want to remove the account from the device.

# Configure Auto Start
1. Open the *Auto Start* app.
2. Set the *Start delay (s)* option to **30.**
3. Make sure *Goto Home screen after autostart* is UNCHECKED.
4. Tap *Add* next to *Applications* and select Firefox from the list.
5. Finally, set *Auto startup* to **ON.**
6. Press the *Back* button of the back of the iDisplay to get back to the home screen.

# Test the setup

Hold down the power button and tap *Power off* to turn off the iDisplay. Wait a moment, and then turn it back on by holding down the power button until the Android logo appears on screen.

Verify that:

1. Roughly 30 seconds after showing the home screen, Firefox starts up automatically.
2. Firefox loads the home page you set (which will just be gray and show “Device not configured”) on startup.
3. Firefox enters full-screen automatically after a few seconds.

# Configure device for Klogskabet content

Once the iDisplay and Firefox has started up, it’s time to do the final settings.

1. Use the 4-finger unlock gesture described in the Service Manual to show the unlock keypad.
2. Use the code **`0000`** (the default passcode) to get to the screen module settings.
3. Set the *Device ID*. The name can only contain letters a-z, digits 0-9, hyphens and underscores, and it is not case-sensitive. The ID is what is used in the CMS to assign content to the display module. You can either create the display module device in the CMS first (and fill it its name on the device), or you can set up the device and then create a device in the CMS with the same name. The name on the module just has to match one in the CMS.
4. **Recommended:** Change the unlock passcode to a different 4-digit code than `0000`.
5. Tap *Start*, and the module should load the content assigned to it in the CMS, if any.

