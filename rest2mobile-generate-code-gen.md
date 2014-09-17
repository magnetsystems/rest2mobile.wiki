## Generate Code (Command-Line)

<code>r2m</code> is a command-line interface to the rest2mobile code generator. When you run <code>r2m</code>, you enter a simple command shell. At the command line for this shell, you can enter commands for controlling <code>r2m</code> and generating code. 

### General features of <code>r2m</code>

* **?** displays help 
* **Tab** does completion
* **<CTRL>+D** aborts a command
* **exit** exits <code>r2m</code>

### The <code>gen</code> command

The most important <code>r2m</code> command is <code>gen</code>, which generates rest2mobile code from a sample REST request URL and the expected JSON for that request. You have several options for specifying the URL and JSON:

* **REST by example specification file.** Run <code>gen</code> with the <code>-e *filename*</code> option to use a REST by example specification file containing the URL and JSON. See [[Create a REST by Example File| rest2mobile-create-spec-file]].
* **Interactive specification:** When you run <code>gen -i</code>, <code>r2m</code> prompts you for the REST, JSON, and other information it needs to generate the code.
* **Magnet examples.** Run <code>gen -l</code> to display a numbered list of REST by example files developed by Magnet for some common REST-based web services<code>r2m</code>. <code>gen</code> then asks you to specify the number of the file you want to use.
* **Github examples.** Download a REST by example specification file from the Magnet Github repository and generate code from its REST and JSON information. When you use this option, the specification file is saved to your local directory.

### <code>gen</code> full syntax 
<pre>
gen -e --examples| -i --interactive| -l --list| -d --download 
[-c --class *class*] [-p *package*] [-n *namespace*] [-o *dir*] [-f] 
[ios | js | android]</pre>

<table>
<thead>
  <tr>
    <th style="width:30%;">Argument</th>
    <th style="width:70%;">Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>
      <code>-e *filespec*</code><br>
      <code>--examples *filespec*</code>
    </td>
    <td>
      **File mode**. Generate code from a REST by example specification (See [[Create a REST by Example File| 
      rest2mobile-create-spec-file]]). The *filespec* argument can be a URL, a file name, or a directory that
      contains multiple REST by example files. If <code>gen</code> finds more than one file in *filespec*, it
      displays a numbered list of the files and asks you to choose one.
    </td>
  </tr>
  <tr>
    <td>
      <code>-i</code><br>
      <code>--interactive</code>
    </td>
    <td>**Interactive mode**. Generate code from information that you provide interactively to <code>gen</code>.</td>
  </tr>
  <tr>
    <td>
      <code>-l [*num*]</code>
      <code>--list [*num*]</code>  
    </td>
    <td>**Examples mode**. Generate code from one of the the REST by example specification files provided by Magnet. <code>gen</code> displays a numbered list of REST by example files, and you enter the number of the file you want to use. If you already know the number, you can enter <code>gen -l *num*</code> to specify it.</td>
  </tr>
  <tr>
    <td>
      <code>-d *filename*</code>
      <code>--download [*filename*]</code>  
    </td>
    <td>
      **Download mode.** Download a REST by example specification file from the Magnet git repository and 
      generate code from it. The file is saved to the current directory.</td>
  </tr>
  <tr>
    <td>
      <code>-c *ClassName*</code><br>
      <code>--class *ClassName*</code></td>
    <td>The name of the class that <code>gen</code> generates for the REST request(s).</td>
  </tr>
  <tr>
    <td>
      <code>-n *prefix*</code><br>
      <code>--namespace *prefix*</code></td>
    <td>
      **iOS and JavaScript only.** The prefix string that <code>gen</code> should prepend to
      the class(es) it creates.
    </td>
  </tr>
  <tr>
    <td>
      <code>-p *package_name*</code><br>
      <code>--package *package_name*</code></td>
    <td>
      **Android only.** The Java package name for the class that <code>gen</code> generates. The default is
      <code>com.magnet</code>.
    </td>
  </tr>
  <tr>
    <td>
      <code>-o *directory*</code><br>
      <code>--output *directory*</code></td>
    <td>
      The directory where <code>gen</code> saves the generated code. The default is 
      <code>*current_directory*/mobile</code>.
    </td>
  </tr>
  <tr>
    <td>
      <code>-f</code><br>
      <code>--force</code></td>
    <td>
      Delete the existing output directory and its contents before generating new code.
    </td>
  </tr>
  <tr>
    <td>
      <code>ios | android | javascript</code><br>
    <td>
      The platform for which <code>gen</code> should generate code. By default, <code>gen</code> generates code
      for all three platforms at the same time. Separate multiple platforms with spaces.
    </td>
  </tr>
</tbody>
</table>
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
 