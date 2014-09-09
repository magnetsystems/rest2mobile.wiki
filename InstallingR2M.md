# Installing rest2mobile
## Prerequisites
* Java JDK 1.6 or later
* Latest version of Android Studio or IntelliJ IDEA
* Network access. The generated code uses the Magnet SDK, which is only available for R2M from the Maven repository.
* Android minSDKVersion value of 16 or later.

## Obtaining the rest2mobile Plugin
The R2M plugin package for Android is available in the IntelliJ JetBrains plugin repository, or you can download from this Github site it to your workstation.

## Installing the Plugin

**To install the rest2mobile plugin from the JetBrains repository:**

1. Run Android Studio or IntelliJ IDEA.
2. From the menu bar, select **Android Studio > Preferences** or **IntelliJ IDEA > Preferences**.
3. In the lefthand list, scroll down to the **IDE Settings** section and select **Plugins**.
4. In the lower lefthand corner of the **Plugins** pane, click **Install JetBrains plugin**.
5. At the top left of the **Browse JetBrains Plugins** dialog, use the search box to search for Magnet. 
6. You should see **Magnet r2m Plugin** in the list. Install this plugin, then restart Android Studio.

**To install the rest2mobile plugin from your local workstation:**

1. Run Android Studio.
2. From the menu bar, select **Android Studio > Preferences**.
3. In the lefthand list, scroll down to the **IDE Settings** section and select **Plugins**.
4. In the lower righthand corner of the **Plugins** pane, click **Install plugin from disk**.
5. Browse to the the downloaded plugin package, and double-click it to select it.
6. Restart Android Studio.

## Verifying the Installation
If the installation is successful, a new Magnet menu item appears in the Android Studio menu bar. To start the plugin, select Magnet > Rest Controller.
