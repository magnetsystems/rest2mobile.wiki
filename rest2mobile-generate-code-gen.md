## Generate Code (Command-Line)

<code>r2m</code> is a command-line interface to the rest2mobile code generator. When you run <code>r2m</code>, you enter a simple command shell. At the command line for this shell, you can enter commands for controlling <code>r2m</code> and generating code. 

### General features of <code>r2m</code>

* <code>?</code> displays help 
* **Tab** does completion
* **<CTRL>+D** aborts a command
* <code>exit</code> exits <code>r2m</code>

### The <code>gen</code> command

The most important <code>r2m</code> command is <code>gen</code>, which generates rest2mobile code from a sample REST request URL and the expected JSON for that request. You have several options for specifying the URL and JSON:

* **REST by example specification file.** Run <code>gen</code> with the <code>-e *filename*</code> option to use a REST by example specification file containing the URL and JSON. See [[Create a REST by Example File| rest2mobile-create-spec-file]].
* **Magnet examples.** Run <code>gen -l</code> to display a list of REST by example files developed by Magnet for some common REST-based web services<code>r2m</code>.
* **Interactive specification:** When you run <code>gen -i</code>, <code>r2m</code> prompts you for the REST, JSON, and other information it needs to generate the code.

### <code>gen</code> full syntax 
<pre>
gen -e | -i | -l | -d [-c *class*] [-p *package*] [-n *namespace*] [-o *dir*] [-f] [ios | js | android]</pre>

The gen command generates native Android, iOS, and JavaScript code for your mobile app to interface with REST APIs. First create a REST specification by example; then pass the specification to the get command with the -e option (or run **gen -i** to have r2m prompt you for the specification). The get command uses the specification to build the code for you. 

The REST specification by example file is essentially a request/response example for the REST API your app connects to. You can create the spec by simply copying and pasting request/response examples from the developer documentation for the particular API. For information about creating the specification file, see [[Create the r2m specification file]].
 
You can also run **gen -l** to see a list of samples specifications included with r2m.
 
You can run the gen command in interactive mode with the -i option. r2m prompts you for the necessary arguments and the REST specification.
 
#### Arguments
 
**\<platform>**

Where <platform> is the mobile platform for which to generate assets. If you do not specify the platform, the command generates code for all platforms. Valid values are **ios**, **android**, and **js**.

To specify multiple platforms, enter the platforms separated by spaces: **ios android js**.
 
#### Options
 
**-i | --interactive**

Run the gen command in interactive mode. This means that the gen command prompts you for the necessary arguments and the REST specification. For example:
 
 	gen -i
 
**-l | --list**

Show a list of available sample REST specifications to try out:
 
 	gen -l
 
**-d | --download \<file>**

Use an existing REST specification from the Magnet git repository. The specification is downloaded locally.
 
 	gen -d google-distance.txt
 
**-e | --examples \<location>**

The location of the REST specification. It can be a URL, file, or directory containing multiple specifications. This option is mandatory unless you run **gen -i** or **gen -l**. For example:
 
 	gen -e c:\users\maria\r2m\google-distance.txt
 
 **-c | --class \<name>**

The name of the class to generate. The default is''RestController''. For example:
 
 	gen -e c:\users\maria\r2m\google-distance.txt -c GoogleDistance
 
 **-n | --namespace \<prefix>**

The namespace prefix to add to every generated classes (JS and iOS only). For example:
 
 	gen -e c:\users\maria\r2m\google-distance.txt -n GG
 
 **-p | --package \<package>**

For Android only: specify the package name for the generated Android classes. The default is ''com.magnet''. For example:
 
 	gen -e c:\users\maria\r2m\google-distance.txt -p com.myapp
 
**-o | --out \<directory>**

The output directory where the generated assets are saved. The default output directory is *mobile*. For example:
 
 	gen -e c:\users\maria\r2m\google-distance.txt -o c:\users\maria\r2m\output
 
**-f | --force**

Use the -f option to delete the existing output directory (with previously generated code) before the new code is generated in the directory. For example: 
 
 	gen -e c:\users\maria\r2m\google-distance.txt -f
 