## Get Started (Command-Line)
Besides plugins for Android Studio, IntelliJ IDEA, and Xcode, rest2mobile provides a command-line tool called <code>r2m</code>. This tool is primarily for JavaScript developers; Magnet supports JavaScript as a way of providing rest2mobile for mobile platforms other than Android and iOS, by allowing you to use rest2mobile in a mobile web app. 

The command-line tool generates Android or iOS code for developers who are using environments not supported by the plugins.

To use <code>r2m</code>, you need to download the rest2mobile SDK and the tool.

### Prerequisites
<code>r2m</code> runs on the following platforms:

* Windows® 7 or later
* Mac® OS X® 10.08 or later
* Linux® Ubuntu® 12
 
In addition to the prerequisites for each mobile platform, <code>r2m</code> itself requires Java JDK 6 or later.

### Set Up

### Install r2m and the rest2mobile SDK
To set up your development environment, start by installing <code>r2m</code> and the rest2mobile SDK library.

**For a Mac OS X or Linux workstation**

1. To get <code>r2m</code>, open a terminal and enter the following command:<br>
brew install https://raw.githubusercontent.com/magnetsystems/r2m-cli/master/brew/r2m.rb</pre>
(To obtain <code>brew</code>, go to <code>http://brew.sh/</code>).
2. Download the rest2mobile library:
  1. Navigate to the rest2mobile JavaScript repository: https://github.com/magnetsystems/r2m-sdk-js.
  2. To obtain the entire SDK, clone the entire repository to your local workstation (**Hint:** Click on the clipboard under the **clone URL** box in the center right of the screen to copy the clone URL to your clipboard). To obtain just the SDK JavaScript file, open the **src* folder in the code view and then download 
<code>magnet-sdk.js</code>.

**For a Windows workstation**

1. Download the latest release of the <code>r2m</code> zip file from<br>
<code>https://github.com/magnetsystems/r2m-cli/releases</code>. 
2. Unzip the rest2mobile zip file to a directory, then add <code>*directory*/bin</code> to your path.
3. Download the rest2mobile SDK:
  1. Navigate to the rest2mobile JavaScript repository: <code>https://github.com/magnetsystems/r2m-sdk-js</code>.
  2. To obtain the SDK JavaScript file, open the **src** folder in the code view and then download
<code>magnet-sdk.js</code>. If you have Git available on your workstation, you can also download the entire SDK
by cloning the entire repository to your local workstation (**Hint:** Click on the clipboard under the **clone URL** box in the center right of the screen to copy the clone URL to your clipboard).