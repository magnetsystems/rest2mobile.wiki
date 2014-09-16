## Get Started (iOS)

### System Requirements

* Mac OS X Mavericks or later
* Xcode 5.0.1
* CocoaPods
* Git 1.8.0 or later

### Set up your development environment

To set up your development environment to use the plugin:

1. Download the plugin from<br> <code>https://github.com/magnetsystems/r2m-plugin-ios/releases</code><br> to this folder (create it if it's not there):  
   <code>~/Library/Application Support/Developer/Shared/Xcode/Plug-ins</code>
2. Restart Xcode.
3. Update your podfile build file:
 1. 
 2. Enter the following lines:
<pre>
    platform :ios, '7.0'
    pod 'MagnetMobileServer', :git => 'https://github.com/magnetsystems/r2m-sdk-ios.git'
</pre>
 3. Open a terminal. To install the rest2mobile SDK, at the command line enter the following:
<pre> 
    $ pod install
</pre> 

## Run the plugin

After the installation, a Magnet menu appears in the menu bar. To start the plugin, select<br> **Magnet > REST Controller**.

