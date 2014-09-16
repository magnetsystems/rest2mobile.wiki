## Get Started (JavaScript)
This topic describes how to set up a JavaScript development environment to use rest2mobile. Magnet supports JavaScript as a way of providing rest2mobile for mobile platforms other than Android and iOS, by allowing you to use rest2mobile in a mobile web app. 

To access the features of rest2mobile, you need to install the rest2mobile SDK and the <code>r2m</code> command-line tool. Once you have these components installed, you can generate JavaScript code based on example REST URLs and JSON responses, and then call this code from your JavaScript apps.

### SDK and r2m Prerequisites

To use rest2mobile and the <code>r2m</code> tool, your development environment must have Java JDK 6 or later.

## Supported OS
You can develop JavaScript apps with rest2mobile on the following platforms:
* Windows® 7 or later
* Mac® OS X® 10.08 or later
* Linux® Ubuntu® 12 or later

## Set Up

### Install r2m and the rest2mobile SDK
To set up your development environment, start by installing <code>r2m</code> and the rest2mobile SDK library.

**For Mac OS X or Linux**

1. To download <code>r2m</code>, open a terminal and enter the following command:<br>
brew install https://raw.githubusercontent.com/magnetsystems/r2m-cli/master/brew/r2m.rb</pre>
(To obtain <code>brew</code>, go to <code>http://brew.sh/</code>).
2. Download the rest2mobile library:
  1. Navigate to the rest2mobile JavaScript repository: https://github.com/magnetsystems/r2m-sdk-js.
  2. To obtain the entire SDK, clone the entire repository to your local workstation (**Hint:** Click on the clipboard under the **clone URL** box in the center right of the screen to copy the clone URL to your clipboard). To obtain just the SDK JavaScript file, open the **src* folder in the code view and then download 
<code>magnet-sdk.js</code>.

**For Windows**

1. Download the latest release of the <code>r2m</code> zip file from<br>
<code>https://github.com/magnetsystems/r2m-cli/releases</code>. 
2. Unzip the rest2mobile zip file to a directory, then add <code>*directory*/bin</code> to your path.
3. Download the rest2mobile SDK:
  1. Navigate to the rest2mobile JavaScript repository: <code>https://github.com/magnetsystems/r2m-sdk-js</code>.
  2. To obtain the SDK JavaScript file, open the **src** folder in the code view and then download
<code>magnet-sdk.js</code>. If you have Git available on your workstation, you can also download the entire SDK
by cloning the entire repository to your local workstation (**Hint:** Click on the clipboard under the **clone URL** box in the center right of the screen to copy the clone URL to your clipboard).

To set up your development environment, start by installing <code>r2m</code> and the rest2mobile SDK library.
   
### Set Up Apps
Once you have the SDK and <code>r2m</code> installed, set up your app to use the SDK.

**For a PhoneGap or web app:**

1. Copy <code>magnet-sdk.js</code> into a directory in the project for your app, such as <code>js/</code>
1. Edit the HTML file containing your app.
2. Add the following line to the ````<head>```` element:
````
<script type="text/JavaScript" src="js/magnet-sdk.js"></script>
````
3. Save the file.

**For a Node.js app:**

1. Open a terminal, then from the command line, navigate to the root directory of your <code>node.js</code>
project. 
2. Copy <code>magnet-sdk.js</code> into a directory in your project, such as <code>lib/</code>
3. In your app logic, add the following line:
<pre>
var MagnetJS = require('./lib/magnet-sdk');</pre>
