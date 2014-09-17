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
