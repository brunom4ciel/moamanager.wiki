# Structure of packages and files.

<ul>
<li><b>moam</b>
<ul>
<li><b>components</b> // package of components that extend the functionality of the application.
<ul>
<li><b>about</b></li>
<li><b>alert</b></li>
<li><b>analyze</b></li>
<li><b>backup</b></li>
<li><b>creator</b></li>
<li><b>data</b></li>
<li><b>evaluation</b></li>
<li><b>experiment</b></li>
<li><b>extract</b></li>
<li><b>files</b></li>
<li><b>generator</b></li>
<li><b>home</b></li>
<li><b>index</b></li>
<li><b>learner</b></li>
<li><b>learner_base</b></li>
<li><b>method</b></li>
<li><b>methodology</b></li>
<li><b>methodology_type</b></li>
<li><b>moa</b></li>
<li><b>resource</b></li>
<li><b>scripts</b></li>
<li><b>settings</b></li>
<li><b>statistical</b></li>
<li><b>stream</b></li>
<li><b>stream_type</b></li>
<li><b>task_list</b></li>
<li><b>template_method</b></li>
<li><b>template_method_list</b></li>
<li><b>template_stream</b></li>
<li><b>template_stream_list</b></li>
<li><b>trash</b></li>
<li><b>user</b></li>
</ul>

</li>
<li><b>core</b> // the core package has the requirements to start an application.
<ul> 
<li><a href="https://github.com/brunom4ciel/moamanager/wiki/moam%5Ccore%5Ctemplate.php">template.php</a> // Template class</li>
<li>properties-sample.php // Properties class copy</li>
<li><a href="https://github.com/brunom4ciel/moamanager/wiki/moam%5Ccore%5Cproperties.php">properties.php</a> // Properties class</li>
<li><a href="https://github.com/brunom4ciel/moamanager/wiki/moam%5Ccore%5Ciexception.php">iexception.php</a> // Interface that define the class Exception.</li>
<li><a href="https://github.com/brunom4ciel/moamanager/wiki/moam%5Ccore%5Cframework.php">framework.php</a> // Framework class</li>
<li><a href="https://github.com/brunom4ciel/moamanager/wiki/moam%5Ccore%5Ccustomexception.php">customexception.php</a> // Extend the Exception class.</li>
<li><a href="https://github.com/brunom4ciel/moamanager/wiki/moam%5Ccore%5Capplication.php">application.php</a> // Application Class</li>
<li><a href="https://github.com/brunom4ciel/moamanager/wiki/moam%5Ccore%5Cappexception.php">appexception.php</a> // Extend the CustomException class</li>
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
<li><b>core</b> // the core sub-package has the native extensions of the application.</li>
<li><b>phpmailer</b> //the phpmailer sub package has the necessary libraries to instantiate phpmailer. All third-party extensions can be connect to the application by creating a package with the unique name inside the libraries package.</li>
</ul>
<li><b>resource</b> // the features package has the extensions of static files like figures and documents in general.</li>
<li><b>templates</b> // the templates package has the plug-in extensions to customize the application.</li>
<li><a href="https://github.com/brunom4ciel/moamanager/wiki/moa.index.php">index.php</a> <i>// responsible for launching the application.</i></li>
</ul>
</li>
</ul>