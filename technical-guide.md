# Structure of packages and some files.

<ul>
<li><b>moam</b>
<ul>
<li><b>components</b> // package of components that extend the functionality of the application.
<ul>
<li><b>about</b> // tool presentation.</li>
<li><b>alert</b> // message box</li>
<li><b>backup</b> // backup manager</li>
<li><b>extract</b> // extract metrics in files</li>
<li><b>files</b> // file manager</li>
<li><b>generator</b> // script creator</li>
<li><b>home</b> // default page on authentication</li>
<li><b>index</b> // default page on not authenticated</li>
<li><b>moa</b> // executes moa scripts</li>
<li><b>resource</b> // download manager of files</li>
<li><b>scripts</b> // script manager</li>
<li><b>settings</b> // settings manager</li>
<li><b>statistical</b> // statistical tests</li>
<li><b>task_list</b> // displays a list of active and inactive processes</li>
<li><b>trash</b> // trash manager</li>
<li><b>user</b></li>
</ul>

</li>
<li><b>core</b> // the core package has the requirements to start an application.
<ul> 
<li><a href="https://github.com/brunom4ciel/moamanager/wiki/moam%5Ccore%5Ctemplate.php">template.php</a> // Template class</li>
<li>properties-sample.php // Properties class copy</li>
<li><a href="https://github.com/brunom4ciel/moamanager/wiki/moam%5Ccore%5Cproperties.php">properties.php</a> // Properties class</li>
<li><a href="https://github.com/brunom4ciel/moamanager/wiki/moam%5Ccore%5Ciexception.php">iexception.php</a> // Interface that defines the class Exception.</li>
<li><a href="https://github.com/brunom4ciel/moamanager/wiki/moam%5Ccore%5Cframework.php">framework.php</a> // Framework class</li>
<li><a href="https://github.com/brunom4ciel/moamanager/wiki/moam%5Ccore%5Ccustomexception.php">customexception.php</a> // Extends the Exception class.</li>
<li><a href="https://github.com/brunom4ciel/moamanager/wiki/moam%5Ccore%5Capplication.php">application.php</a> // Application Class</li>
<li><a href="https://github.com/brunom4ciel/moamanager/wiki/moam%5Ccore%5Cappexception.php">appexception.php</a> // Extends the CustomException class</li>
<li><a href="https://github.com/brunom4ciel/moamanager/wiki/moam%5Ccore%5Cabstractapplication.php">abstractapplication.php</a> // Abstract Application class</li>
</ul>
</li>
<li><b>includes</b> // the includes package has the necessary libraries and parameterizations to instantiate an application.
<ul>
<li><a href="https://github.com/brunom4ciel/moamanager/wiki/moam%5Cinclues%5Cdefines.php">defines.php</a> // Responsible for defining others constants</li> 
<li><a href="https://github.com/brunom4ciel/moamanager/wiki/moam%5Cinclues%5Cbootstrapping.php">bootstrapping.php</a> <i>// Responsible for loading application dependencies and framework.</i></li>
</ul>
</li>

<li><b>language</b> // the language package has the language extensions for the application components.</li>
<li><b>libraries</b> // the libraries package has extensions through libraries and can be shared among all components.</li>
<ul>
<li><b>core</b> // the core sub-package has the native extensions of the application.
<ul>
<li><b>date</b> // date and time.</li>
<li><b>db</b> // database access</li>
<li><b>email</b> // sends mail </li>
<li><b>file</b> // file manager</li>
<li><b>json</b> // json manager </li>
<li><b>log</b> // execution history</li>
<li><b>menu</b> // custom menu application</li>
<li><b>mining</b> // extract metrics</li>
<li><b>sms</b> //sends SMS</li>
<li><b>sys</b> // system functions</li>
<li><b>user</b> // user manager</li>
<li><b>utils</b> // utils functions
<ul><li><a href="https://github.com/brunom4ciel/moamanager/wiki/moam%5Clirbaries%5Ccore%5Cutils%5CUtils.php">Utils.php</a> // Utils class</li></ul>
</li>
</ul>

</li>
<li><b>phpmailer</b> //the phpmailer sub package has the necessary libraries to instantiate phpmailer. All third-party extensions can be connected to the application by creating a package with the unique name inside the libraries package.</li>
</ul>
<li><b>resource</b> // the features package has the extensions of static files such as figures and documents in general.</li>
<li><b>templates</b> // the templates package has the plug-in extensions to customize the application.</li>
<li><a href="https://github.com/brunom4ciel/moamanager/wiki/moa.index.php">index.php</a> <i>// responsible for launching the application.</i></li>
</ul>
</li>
</ul>