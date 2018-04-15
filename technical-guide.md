# Structure of packages and files.

<ul>
<li><b>moam</b>
<ul>
<li><b>components</b> // package of components that extend the functionality of the application.</li>
<li><b>core</b> // the core package has the requirements to start an application.
<ul> 
<li>template.php // Template class</li>
<li>properties-sample.php // Properties class copy</li>
<li>properties.php // Properties class</li>
<li>iexception.php // Interface that define the class Exception.</li>
<li>framework.php // Framework class</li>
<li>customexception.php // Extend the Exception class.</li>
<li>application.php // Application Class</li>
<li>appexception.php // Extend the CustomException class</li>
<li>abstractapplication.php // Abstract Application class</li>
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
<li><b>core</b> // the core sub-package has the native extensions of the application.</li>
<li><b>phpmailer</b> //the phpmailer sub package has the necessary libraries to instantiate phpmailer. All third-party extensions can be connect to the application by creating a package with the unique name inside the libraries package.</li>
</ul>
<li><b>resource</b> // the features package has the extensions of static files like figures and documents in general.</li>
<li><b>templates</b> // the templates package has the plug-in extensions to customize the application.</li>
<li><a href="https://github.com/brunom4ciel/moamanager/wiki/moa.index.php">index.php</a> <i>// responsible for launching the application.</i></li>
</ul>
</li>
</ul>