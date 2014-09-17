## Set Up JavaScript Apps
Once you have the rest2mobile SDK and <code>r2m</code> installed, set up your apps to use the SDK.

### Set Up PhoneGap or Web Apps

1. Copy <code>magnet-sdk.js</code> into a directory in the project for your app, such as <code>js/</code>
2. Edit the HTML file containing your app.
3. Add the following line to the <code>&lt;head&gt;</code> element:
<pre>
&lt;script type="text/JavaScript" src="js/magnet-sdk.js"&gt;&lt;/script&gt;</pre>
4. Save the file.

### Set Up Node.js Apps

1. Open a terminal, then from the command line, navigate to the root directory of your <code>node.js</code>
project. 
2. Copy <code>magnet-sdk.js</code> into a directory in your project, such as <code>lib/</code>
3. In your app logic, add the following line:
<pre>
var MagnetJS = require('./lib/magnet-sdk');</pre>
