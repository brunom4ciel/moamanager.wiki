<pre>
/**
 * Abstract class AbstractApplication
 * 
 * @package    moam\core
 *
 */
abstract class AbstractApplication

	/**
	 * HTTP Request variables. This is a 'superglobal', or automatic 
	 * global, variable. This simply means that it is available in all 
	 * scopes throughout a script. An associative array that by default 
	 * contains the contents of $_GET, $_POST.
	 *
	 * @param string $keyname	key name array
	 *
	 * @return mixed
	 */
    public static function getParameter($keyname)
	
	/**
	 * Set HTTP variable. 
	 * 
	 * @param string 	$keyname	key name array
	 * @param mixed		$value		value
	 * 
	 * @return void
	 */
    public static function setParameter($keyname, $value)
	

	/**
	 * Get the value of the component name HTTP variable.
	 *  
	 * @return string
	 */
    public static function getComponent()
   

	/**
	 * Get the value of the controller name HTTP variable.
	 *  
	 * @return string
	 */
    public function getController()
   

