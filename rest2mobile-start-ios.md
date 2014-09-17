## Get Started (iOS)
To set up XCode for rest2mobile, download and install the XCode plugin from Github, and create or update your pod file to use the rest2mobile SDK library. These tasks are independent of each other, so you can do them in any order.

The plugin allows you to generate rest2mobile code without exiting or transferring from XCode. In the plugin user interface, you enter a sample REST request and the JSON you expect to receive. The plugin responds by generating the code you need to send REST requests and retrieve JSON data. 

The updates to the build file allow XCode to get rest2mobile software from the Github repository.

### System Requirements

* Mac OS X Mavericks or later
* Xcode 5.0.1
* CocoaPods
* Git 1.8.0 or later

### Install the Plugin

**To install the rest2mobile plugin:**

1. Download the plugin from<br> 
   <code>https://github.com/magnetsystems/r2m-plugin-ios/releases</code><br> to this folder (create it if it's not there):  
   <code>~/Library/Application Support/Developer/Shared/Xcode/Plug-ins</code>
2. Restart Xcode.
3. Look for the **Magnet** menu item in the menu bar. Select the menu item. The item **Magnet > REST Controller** appears.

### Set Up the Build Environment

**To set up your build environment for rest2mobile:**

1. If you already have a pod file, edit it. Otherwise, create a new pod file in your project directory.
2. In the pod file, add the following lines:
<pre>
    platform :ios, '7.0'
    pod 'MagnetMobileServer', :git => 'https://github.com/magnetsystems/r2m-sdk-ios.git'</pre>
3. Open a terminal. Navigate to your project directory, then enter the following command:
<pre> 
    $ pod install</pre>
