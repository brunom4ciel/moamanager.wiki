/**
 * Abstract class Application
 * 
 * @package    moam\core
 *
 */


	/**
	 * HTTP Request variables. This is a 'superglobal', or automatic 
	 * global, variable. This simply means that it is available in all 
	 * scopes throughout a script. An associative array that by default 
	 * contains the contents of $_GET, $_POST.
	 *
	 * @param string $keyname	key name array
	 *
	 * @return midex
	 */
	public static function getParameter($keyname)
	{
		switch ($_SERVER['REQUEST_METHOD']) {
			case 'POST':

				if (strpos($_SERVER['CONTENT_TYPE'], "multipart/form-data") === false) {
					// possui upload
				} else {
					// nao possui docs

					if (isset($_POST[$keyname]))
						$_REQUEST[$keyname] = $_POST[$keyname];
				}

				break;
			case 'GET':

				break;
			case 'PUT':

				$post_vars = null;

				parse_str(file_get_contents("php://input"), $post_vars);
				$_REQUEST = $post_vars;

				break;
			case 'DELETE':

				parse_str(file_get_contents("php://input"), $post_vars);
				$_REQUEST = $post_vars;

				break;
		}

		if (isset($_REQUEST[$keyname]))
			return $_REQUEST[$keyname];
		else
			return null;
	}

	/**
	 * Set HTTP variable. 
	 * 
	 * @param string 	$keyname	key name array
	 * @param mixed		$value		value
	 * 
	 * @return void
	 */
	public static function setParameter($keyname, $value)
	{
		$_REQUEST[$keyname] = $value;
	}

	/**
	 * Get the value of the component name HTTP variable.
	 *  
	 * @return string
	 */
    public static function getComponent()
    {
        return self::getParameter('component');
    }

	/**
	 * Get the value of the controller name HTTP variable.
	 *  
	 * @return string
	 */
    public function getController()
    {
        return self::getParameter('controller');
    }

