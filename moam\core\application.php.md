<pre>
/**
 * Application class
 * 
 * @package    moam\core
 *
 * @copyright  Copyright (C) 2015 - 2017 Open Source CIn/UFPE, Inc. All rights reserved.
 * @license    GNU General Public License version 2 or later; see LICENSE.txt
 * 
 */

class Application extends AbstractApplication
{

    private $outputview = "";

    private $session_id = null;

	/**
	 * new Application Class
	 *
	 * @return Application
	 * 
	 */
    public static function getInstance()
    
	/**
	 * get templates path
	 * 
	 * @return string
	 *  
	 */
    public static function getPathTemplate()
    
	/**
	 * execute application
	 * 
	 * @return void
	 *  
	 */
    public function execute()
   
	/**
	 * Import the language variables
	 *  
	 */
    private function language()
    
	/**
	 * Interprets the language variables.
	 *  
	 */
    private function loadAndDefineConstsFromINI($filename = "")
    
	/**
	 * execute component
	 * 
	 * @return void
	 *  
	 */
    private function component()
    
	/**
	 * Execute template
	 *
	 * @param string $template	define name
	 * @param string $template_view define name view
	 *
	 * @return void
	 */
    private function template($template = "default", $template_view = "default")
    
	/**
	 * Verifies that there is an authenticated user.
	 * 
	 * @return boolean
	 * 
	 */
    public function is_authentication()
    
	/**
	 * Read username
	 * 
	 * @return string
	 */
    public function getUser()
    
	/**
	 * Read user type 
	 * 
	 * @return string
	 */
    public function getUserType()
    	
	/**
	 * Read user id
	 * 
	 * @return string
	 */
    public function getUserId()
    	
	/**
	 * Log out if there is any one authenticated.
	 * 
	 * @param string http_referer URI to redirect
	 * 
	 * @return void
	 */
    public function logout($http_referer = null)
    
	/**
	 * authenticate user in application 
	 * 
	 * @param string $email	define name
	 * @param string $type define name view
	 * @param string $user_id define name view
	 * @param string $workspace defines workspace of user
	 * 
	 * @return string
	 */
    public function authentication($email, $type, $user_id, $workspace)
    
	/**
	 * Read user workspace
	 * 
	 * @return string
	 */
    public function getUserWorkspace()
    
	/**
	 * An alert box is often used if you want to make sure information 
	 * comes through to the user.
	 * 
	 * @param $msg message
	 * @param $http_referer URL redirect
	 * 
	 * @return void
	 */
    public function alert($msg = "", $http_referer = null)
        
	/**
	 * To redirect URL.
	 * 
	 * @param $url_to URL destine
	 * 
	 * @return void
	 */
    public function redirect($url_to = "")
    
	/**
	 * Session start
	 * 
	 * @return void
	 */	 
    public function session_open()
    
	/**
	 * Session destroy
	 * 
	 * @return void
	 */	 
    public function session_end()
    
	/**
	 * Session close
	 * 
	 * @return void
	 */	 
    public function session_close()
    
	/**
	 * Defines session constants
	 * 
	 * @return void
	 */	 
    public function session_constants()
    
	/**
	 * Force download file
	 * 
	 * @param $data content
	 * @param $type mime type
	 * @param $filename defines file name
	 * 
	 * @return void
	 */ 
    public function force_download($data, $type, $filename = "")
    
