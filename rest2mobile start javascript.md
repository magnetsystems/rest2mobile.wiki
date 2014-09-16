## Get Started (JavaScript)
This topic describes how to set up a JavaScript development environment to use rest2mobile. Magnet supports JavaScript as a way of providing rest2mobile for mobile platforms other than Android and iOS, by allowing you to use rest2mobile in a mobile web app. 

To access the features of rest2mobile, you need to install the rest2mobile SDK and the command-line tool <code>r2m</code>.

### SDK and r2m Prerequisites

To use rest2mobile and the <code>r2m</code> tool, your development environment must have Java JDK 6 or later.

## Supported OS
You can develop JavaScript apps with rest2mobile on the following platforms:
* Windows® 7 or later
* Mac® OS X® 10.08 or later
* Linux® Ubuntu® 12 or later

## Set Up

### Mac OS X or Linux

1. Install <code>r2m</code> by opening a terminal and entering the following command:
brew install https://raw.githubusercontent.com/magnetsystems/r2m-cli/master/brew/r2m.rb</pre>
(To obtain <code>brew</code>, go to <code>http://brew.sh/</code>.

### Windows  
1. Download the latest release of the <code>r2m</code> zip file from<br>
<code>https://github.com/magnetsystems/r2m-cli/releases</code>. 
2. Unzip the rest2mobile zip file and add r2m to the path.
3. Import the rest2mobile SDK:
   * For PhoneGap or a web app, instructions are [here](https://github.com/magnetsystems/rest2mobile/wiki/Import-the-SDK-(PhoneGap-web-app)).
   * For Node.js apps, instructions are [here](https://github.com/magnetsystems/rest2mobile/wiki/Import-the-SDK-into-your-Node.js-app).

## Run r2m

Once you've installed the r2m CLI and the SDK, you are ready to start. For instructions on how to run r2m, see the [r2m wiki](https://github.com/magnetsystems/r2m-cli/wiki).
