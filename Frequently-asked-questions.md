Click on a question to view more information.

<details>
<summary>Where can I download SignalCheck?</summary>

SignalCheck is only available through Google Play. You can check it out online [here](https://play.google.com/store/apps/developer?id=Blue+Line+Computing) or through the Play Store app on your device.
</details>

<details>
<summary>Is SignalCheck free?</summary>

There are two versions of SignalCheck: [SignalCheck Lite](https://play.google.com/store/apps/details?id=com.blueline.signalchecklite) and [SignalCheck Pro](https://play.google.com/store/apps/details?id=com.blueline.signalcheck). SignalCheck Lite is completely free, with no ads, trial periods, or obligation to pay at any time. SignalCheck Pro has a small cost, but it includes extra features and you will never be required to pay again. Please keep in mind that you are supporting further development of the app with your purchase of SignalCheck Pro. Optional [donations](https://bluelinepc.com/donate/) are accepted via PayPal or within SignalCheck Pro via Google Play. Look at the next question for the differences between Pro and Lite.
</details>

<details>
<summary>What is the difference between SignalCheck Lite and SignalCheck Pro?</summary>

[SignalCheck Lite](https://play.google.com/store/apps/details?id=com.blueline.signalchecklite) is free. It includes all of the basic functionality to check your cellular and wi-fi signal levels on your device. The methods to check your signals in the Lite version are similar to the paid version; Pro users do not have the ability to see more frequent data updates, but there is an option to enable “hidden” data that can possibly show pending connections on some devices. Both versions will give you useful features like LTE cell IDs, site-specific indicators, and LTE band/frequency information.

For a very small price, [SignalCheck Pro](https://play.google.com/store/apps/details?id=com.blueline.signalcheck) adds many extra features, including:

* Significantly faster app updates (weeks or months sooner)
* Option to add custom “notes” to sites (ie “Springfield High School Tower”)
* Logging capabilities
* “Neighbor cell” display — sites in range of your device that are not currently connected, including neighbor notes if recorded
* Home screen widget
* Customizable status bar icon to show current signal strength and/or connection type
* Customizable status bar icon to show current CDMA 1X signal strength
* Customizable alert notifications for many user-defined parameters such as LTE/NR bands, connection loss, or site pattern matching
* Option to show street address of CDMA 1X base station (some providers do not support this; see question below)
* Option to show EV-DO/eHRPD sector ID (HTC devices only)
* Ability to quickly reset your data connection through the menu or by an optional on-screen button (root access is required; see question below)
* Option to keep the screen on while viewing the app
* Option to automatically launch the app when your device boots
* Option to have the app use or ignore the device’s orientation sensor
* Option to display “hidden” LTE signals that your device is not connecting to
* Shortcuts to system menus, such as Battery Info, Radio Info, Wi-Fi Info, and engineering screens
* ..and more!
</details>

<details>
<summary>Can I use PayPal to get SignalCheck Pro?</summary>

The only way to get any version of SignalCheck is through Google Play. Google Play accepts PayPal, Google Wallet, and other methods of payment for app purchases. If you are unable to use your credit card or bank account with a compatible online service, you can purchase a Google Play gift card online or in thousands of stores. [Click here to find a Google Play gift card retailer near you](https://play.google.com/intl/en-US_us/about/giftcards/).

Many users are also able to use “carrier billing” to make purchases on Google Play. This will bill any purchases to your monthly cellular phone bill account. Check with your cellular provider or [click here](https://support.google.com/googleplay/answer/167794) for more information about payment methods.

Users are not authorized to obtain SignalCheck Pro through methods other than Google Play, and are likely committing a crime if they do so. Come on folks.. it costs less than a cup of coffee, and a free version is available if you can’t afford that! Thousands of hours of development has gone into this app. Please respect that effort. [Donations](https://bluelinepc.com/donate/) are accepted via PayPal if you would like to help motivate further development. Donations are also accepted via Google Play within SignalCheck Pro.
</details>

<details>
<summary>What Android permissions does SignalCheck require? Is SignalCheck going to make telephone calls? Is SignalCheck going to access my pictures? Is SignalCheck going to delete my files?</summary>

SignalCheck only requests permissions that are absolutely necessary for app functionality. Please visit [the Permissions wiki page for more details](https://github.com/bluelinepc/signalcheck/wiki/Permissions).
</details>

<details>
<summary>Why is my device displaying a 5G icon, but SignalCheck is not showing a 5G connection?</summary>

The system 5G icon you are seeing is not technically accurate; it is basically a marketing ploy. Most major providers are displaying the "5G" icon when connected to a site that has 5G available, but does NOT guarantee that your device is actually connected to 5G at that moment. In my opinion, it is very misleading, but it's up to consumers to fight that battle. SignalCheck is very likely showing you the true details of your connection, no matter what the system icon is showing. It has been like this for several years; below is a link to an article from 2019 that discusses it further:
https://www.lightreading.com/mobile/5g/your-5g-icon-is-virtually-meaningless/a/d-id/751238
</details>

<details>
<summary>How can I disable certain alerts, such as the 5G Lost notification?</summary>
You can enable/disable any notifications you want from the Android notifications settings screen for any app. The steps to access this screen varies by device, but in SignalCheck you can go to Preferences > Alerts > All Notification Settings and that will open it up. Disable the "5G Lost" notification (or any others that are enabled that you do not want) and that should resolve your issue.

SAMSUNG USERS: For some reason, Samsung disabled the "Notification Categories" button by default in OneUI 6, but it can be easily re-enabled. Go to your device's Settings app, then choose Notifications > Advanced settings > Manage notification categories for each app. Enable that option. When you go back to the SignalCheck notification settings, you should then see a "Notification Categories" button at the bottom. Tap that, and you will have a lot of useful options that were hidden.
</details>

<details>
<summary>Why is the Base Station Location (BSL) missing or showing the wrong address?</summary>

This is a SignalCheck Pro feature available on CDMA devices. CDMA 1X base stations broadcast a latitude and longitude that is designed to represent the site’s location. SignalCheck takes this information and geocodes it into a street address, displaying it in the BSL field. Clicking on this address will bring up a map with the location pinpointed. However, some cellular providers do not set the coordinates to the exact site location.

If you are not seeing the BSL field, ensure the “Enable 1X Base Station Geocoder” option is enabled on the Preferences screen. If the BSL field is still not appearing, no valid coordinates are being received for the site you are currently connected to.
</details>

<details>
<summary>Why is the Base Station Location (BSL) stuck on “Locating…”, “Looking up address…”, or “Click for map..”?</summary>

This is a SignalCheck [Pro](https://bluelinepc.com/signalcheck/help/#pro) feature. SignalCheck connects to a geocoding server to generate the BSL address, and displays this message while it is connecting.  If it remains on the screen, the app is having difficulty getting a response from this server. This may be due to a temporary problem with your internet connection or the geocoding server itself. SignalCheck will continue attempting to connect.

However, there is a [known Android bug](https://github.com/bluelinepc/signalcheck/issues/9) that occasionally terminates the geocoding service randomly; a device restart is the only way to resolve this. If your device has an active internet connection, you may want to consider a restart as a potential solution.
</details>

<details>
<summary>Why doesn’t the app show GSM, EV-DO/eHRPD, or LTE site locations?</summary>

Unfortunately, these sites do not transmit any accessible location information. CDMA 1X is the only technology that is capable of this right now. Users can add personal “notes” to GSM/WCDMA/LTE sites they have identified.
</details>

<details>
<summary>Why doesn’t my device show the LTE sector ID (GCI)?</summary>

If this information is missing, it is a limitation of your device. SignalCheck will display all information being reported to the OS.
</details>

<details>
<summary>Why doesn’t my device show the EV-DO/eHRPD sector ID?</summary>

This is a SignalCheck Pro feature, and only HTC devices show the EV-DO/eHRPD sector ID. If you are using an HTC device, ensure the “Show EV-DO/eHRPD Sector ID” option is enabled on the Preferences screen.
</details>

<details>
<summary>Why doesn’t my device show 1X information when connected to LTE?</summary>

Some devices do not have SVLTE (Simultaneous Voice and LTE) support on certain networks. This means that you cannot be on a telephone call and use the LTE data network at the same time. As a result, no 1X signal information might be shown while connected to LTE. Or, newer devices support VoLTE (Voice over LTE) and do not need a 1X connection. This is not a bug, as there is no active 1X connection. Telephone calls still function normally, as the device will automatically switch off LTE whenever necessary.
</details>

<details>
<summary>Why is root permission required to use the Reset Data Connection feature?</summary>

Google removed developer access to control the radio starting with Android 4.2. This change has [frustrated many developers](https://code.google.com/p/android/issues/detail?id=40497), but it is out of our control. ]A custom method to reset the radio has been implemented in SignalCheck, but it does require root in order to access the radio](https://github.com/bluelinepc/signalcheck/issues/6). Google has not responded to numerous requests by developers to reconsider its decision.
</details>

<details>
<summary>Why is my device showing no connection when I know I am connected to a network? Why is my device showing -1 for SID, NID, and BID?</summary>

Some users report that they cannot see any cellular signal information even though they have a valid network connection. Other users have reported seeing invalid values (typically “-1”) for SID, NID, and BID on their devices. Both symptoms are likely a result of cellular location features being disabled on your device. To resolve the issue, enable cellular location features by going to the “Settings” app on your device, and choosing the “Location” or “Location services” item. Ensure that the option to determine location by mobile or cellular networks is enabled. You do not need to enable the option for GPS satellites if you do not wish to do so.

Location services need to be enabled in order for the app to retrieve some cellular signal data from your device. This is an Android security feature. Users who do not wish to enable location services may encounter limitations when using SignalCheck.
</details>

<details>
<summary>Is there an official SignalCheck message board?</summary>

No. But a very popular discussion thread has developed on [S4GRU.com](http://s4gru.com/index.php?/topic/3060-signalcheck-android-app-to-monitor-your-2g3g4g-lte-signal-strengths/) if you would like to participate there. S4GRU is not officially affiliated with SignalCheck or Blue Line Computing in any way, but it is an outstanding site for cellular enthusiasts. SignalCheck owes a lot of its success to S4GRU and its members!
</details>