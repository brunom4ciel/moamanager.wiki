
namespace moam\core;

defined('_EXEC') or die;

/**
 * Responsable 
 *
 * 
 */
abstract class Template

	private static $body = "";
	private static $headers = array();
	private static $title = null;
	
	public static function setTitle($title = null)
	
	public static function getTitle()
	
	public static function setBody($body = "")
	
	public static function getBody()
	
	public static function addHeader($data = array())
	
	public static function clearHeader()
	
	public static function getHeader($index = 0)
	
	public static function getHeaders()
	
	public static function getHeadersHTML()