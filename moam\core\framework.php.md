/**
 * @package    moam\core
 *
 * @copyright  Copyright (C) 2015 - 2017 Open Source CIn/UFPE, Inc. All rights reserved.
 * @license    GNU General Public License version 2 or later; see LICENSE.txt
 */

/**
 * MOAM Framework class.
 *
 */
abstract class Framework extends AbstractApplication

    public static $application = null;

	/**
	 * get instance Application class
	 *  
	 * @return Application
	 */ 
    public static function getApplication()
   

	/**
	 * get instance class name
	 *  
	 * @return class
	 */ 
    public static function getInstance($classname = null)
   

	/**
	 * import library
	 * 
	 * @param $library library name
	 * @param $package package name
	 *  
	 * @return void
	 */ 
    public static function import($library = "", $package = "core")
    