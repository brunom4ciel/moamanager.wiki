## Responsible for defining the constants:

**_EXEC** `// Constant that is checked in included files to prevent direct access.`

**PATH_BASE** `// Constant that define path relative to the server's filesystem.`

Import the files:

[moam\inclues\defines.php](https://github.com/brunom4ciel/moamanager/wiki/moam%5Cinclues%5Cdefines.php); `// Responsible for defining others constants`

[moam\inclues\bootstrapping.php](https://github.com/brunom4ciel/moamanager/wiki/moam%5Cinclues%5Cbootstrapping.php); `// Responsible for import others files`


$application = Framework::getApplication(); `// Instantiate the application.`

$application->execute(); `// Execute the application.`

