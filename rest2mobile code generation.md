## Code Generation (Command-Line)

<code>r2m</code> is a command-line interface to the rest2mobile code generator. When you run <code>r2m</code>, you enter a simple command shell. At the command line for this shell, you can enter commands for controlling <code>r2m</code> and generating code. 

### General features of <code>r2m</code>

* **gen** generate Mobile API
* **?** displays help 
* **Tab** does completion
* **CTRL+D** aborts a command
* **exit** exits <code>r2m</code>

### The <code>gen</code> command

The most important <code>r2m</code> command is <code>gen</code>, which generates rest2mobile code from a sample REST request URL and the expected JSON for that request. You have several options for specifying the URL and JSON:

* **REST by example specification file.** Run <code>gen</code> with the <code>-e *filename*</code> option to use a REST by example specification file containing the URL and JSON. See [[Create a REST by Example File| Rest-By-Example-Specifications]].
* **Interactive specification:** When you run <code>gen -i</code>, <code>r2m</code> prompts you for the REST, JSON, and other information it needs to generate the code.
* **Magnet examples.** Run <code>gen -l</code> to display a numbered list of REST by example files developed by Magnet for some common REST-based web services. <code>gen</code> then asks you to specify the number of the file you want to use.
* **Github examples.** Download a REST by example specification file from the Magnet Github repository and generate code from its REST and JSON information. When you use this option, the specification file is saved to your local directory.

### <code>gen</code> Full Syntax 
<pre>
gen -e --examples| -i --interactive| -l --list| -d --download 
[-c --class *class*] [-p *package*] [-n *namespace*] [-o *dir*] [-j IGNORE] [-f] [-w]
[ios | js | android]</pre>

<table>
<thead>
  <tr>
    <th width="30%">Argument</th>
    <th width="70%">Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>
      <code>-e <i>file</i></code><br>
      <code>--examples <i>file</i></code>
    </td>
    <td>
      <b>File mode</b>. Generate code from a REST by example specification (See 
      [[Create a REST by Example File| rest2mobile-create-spec-file]]). The <i>file</i> argument can be a URL, a 
      file name, or a directory that contains multiple REST by example files. If <code>gen</code> finds more than
      one file in <i>file</i>, it displays a numbered list of the files and asks you to choose one.
    </td>
  </tr>
  <tr>
    <td>
      <code>-i</code><br>
      <code>--interactive</code>
    </td>
    <td><b>Interactive mode</b>. Generate code from information that you provide interactively to <code>gen</code>.</td>
  </tr>
  <tr>
    <td>
      <code>-l [<i>num</i>]</code><br>
      <code>--list [<i>num</i>]</code>  
    </td>
    <td>
      <b>Examples mode</b>. Generate code from one of the the REST by example specification files provided by 
      Magnet. <code>gen</code> displays a numbered list of REST by example files, and you enter the number of the 
      file you want to use. If you already know the number, you can enter <code>gen -l <i>num</i></code> to 
      specify it.
    </td>
  </tr>
  <tr>
    <td>
      <code>-d <i>file</i></code><br>
      <code>--download <i>file</i></code>  
    </td>
    <td>
      <b>Download mode.</b> Download a REST by example specification file from the Magnet git repository and 
      generate code from it. The file is saved to the current directory.</td>
  </tr>
  <tr>
    <td>
      <code>-c <i>class</i></code><br>
      <code>--class <i>class</i></code></td>
    <td>The name of the class that <code>gen</code> generates for the REST request(s).</td>
  </tr>
  <tr>
    <td>
      <code>-n <i>pref</i></code><br>
      <code>--namespace <i>pref</i></code></td>
    <td>
      <b>iOS and JavaScript only.</b> The prefix string that <code>gen</code> should prepend to
      the class(es) it creates.
    </td>
  </tr>
  <tr>
    <td>
      <code>-p <i>name</i></code><br>
      <code>--package <i>name</i></code></td>
    <td>
      <b>Android only.</b> The Java package name for the class that <code>gen</code> generates. The default is
      <code>com.magnet</code>.
    </td>
  </tr>
  <tr>
    <td>
      <code>-o <i>dir</i></code><br>
      <code>--output <i>dir</i></code></td>
    <td>
      The directory where <code>gen</code> saves the generated code. The default is 
      <code><i>current_directory</i>/mobile</code>.
    </td>
  </tr>
  <tr>
    <td>
      <code>-j</code><br>
      <code>--policy</code></td>
    <td>
      Ignore values in JSON payload from which the code generator cannot infer the type. This includes <code>null</code>, empty arrays <code>[]</code>, and empty dictionaries <code>{}</code>. For these values,
the generator will exclude from the object model any properties with invalid json entries.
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
      <code>-w</code><br>
      <code>--open</code></td>
    <td>
      Automatically open the output directory in the explorer once the code is generated 
    </td>
  </tr>
  <tr>
    <td>
      <code>ios|android|js</code>
    <td>
      The platform for which <code>gen</code> should generate code. By default, <code>gen</code> generates code
      for all three platforms at the same time. Separate multiple platforms with spaces.
    </td>
  </tr>
</tbody>
</table>
