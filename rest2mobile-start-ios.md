## Get Started (iOS)

### System Requirements

* Mac OS X Mavericks or later
* Xcode 5.0.1
* CocoaPods
* Git 1.8.0 or later

### Set up your development environment

**To install the rest2mobile plugin:**

1. Download the plugin from<br> 
   <code>https://github.com/magnetsystems/r2m-plugin-ios/releases</code><br> to this folder (create it if it's not there):  
   <code>~/Library/Application Support/Developer/Shared/Xcode/Plug-ins</code>
2. Restart Xcode.
3. Look for the **Magnet** menu item in the menu bar. Select the menu item. The item **Magnet > REST Controller** appears.

**To set up your build environment for rest2mobile:**

1. If you already have a pod file, edit it. Otherwise, create a new pod file in your project directory.
2. In the pod file, add the following lines:
<pre>
    platform :ios, '7.0'
    pod 'MagnetMobileServer', :git => 'https://github.com/magnetsystems/r2m-sdk-ios.git'</pre>
 3. Open a terminal. Navigate to your project directory, then enter the following command:
<pre> 
    $ pod install</pre>
