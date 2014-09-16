## Get Started (JavaScript)
This topic describes how to set up a JavaScript development environment to use rest2mobile. Magnet supports JavaScript as a way of providing rest2mobile for mobile platforms other than Android and iOS, by allowing you to use rest2mobile in a mobile web app. 

To access the features of rest2mobile, you need to install the rest2mobile SDK and the <code>r2m</code> command-line tool.

### SDK and r2m Prerequisites

To use rest2mobile and the <code>r2m</code> tool, your development environment must have Java JDK 6 or later.

## Supported OS
You can develop JavaScript apps with rest2mobile on the following platforms:
* Windows® 7 or later
* Mac® OS X® 10.08 or later
* Linux® Ubuntu® 12 or later

## Set Up
To set up your development environment, start by downloading <code>r2m</code> and the rest2mobile SDK library.

**For Mac OS X or Linux**

1. To download <code>r2m</code>, open a terminal and enter the following command:<br>
brew install https://raw.githubusercontent.com/magnetsystems/r2m-cli/master/brew/r2m.rb</pre>
(To obtain <code>brew</code>, go to <code>http://brew.sh/</code>).
2. To download the rest2mobile library, [[junk]]

**For Windows**

1. Download the latest release of the <code>r2m</code> zip file from<br>
<code>https://github.com/magnetsystems/r2m-cli/releases</code>. 
2. Unzip the rest2mobile zip file to a directory, then add *directory*/bin to your path.
3. Download the rest2mobile SDK:
   * For a PhoneGap or web app:  [[junk]].
   * For a Node.js app:  [[junk]].

For all platforms, you can test your installation by opening a terminal and entering the following command:<br>
<code>r2m</code>.

This starts the command-line tool. To exit, enter <code>exit</code>.