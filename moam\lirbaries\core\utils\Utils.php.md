<pre>

/**
 * @package    moam\libraries\core\utils
 *
 * @copyright  Copyright (C) 2015 - 2017 Open Source CIn/UFPE, Inc. All rights reserved.
 * @license    GNU General Public License version 2 or later; see LICENSE.txt
 */
namespace moam\libraries\core\utils;


class Utils


   
	/*
	 * converts data in CSV notation to a table with HTML notation.
	 * 
	 * @param	string	$csv	data values
	 * 
	 * @return	string
	 */
    function createSheetHtml($csv)
    

    

	/*
	 * converts data from a PHP array to a check box with HTML notation.
	 * 
	 * @param	string	$id	id attribute of html tag;
	 * @param	string	$name	name attribute of html tag;
	 * @param	string	$data	array data values
	 * @param	string	$default	value in the list
	 * @param	string	$style	style attribute of html tag;
	 * @param	string	$class	class attribute of html tag;
	 * @param	string	$event	event attribute of html tag;
	 * 
	 * @return	string
	 */
    public function createSelectList($id, $name, $data, $default = '', $style = '', $class = '', $event = '')
    

 
    
	/*
	 * format file size notation.
	 * 
	 * @param	integer	$bytes	size in bytes
	 * 
	 * @return	string
	 */
    function formatSize($bytes)
    

	/*
	 * get the amount of RAM used.
	 * 
	 * @param	integer	$format_type	format file size notation.
	 * 
	 * @return	string
	 */
    function getRAM($format_type)
    

	/*
	 * get available byte size on disk.
	 * 
	 * @param	string	$directory	path
	 * 
	 * @return	integer
	 */
    public function getFreeSpace($directory = '/')
    

	/*
	 * insert data at the beginning of a file.
	 * 
	 * @param	string	$handle	point resource
	 * @param	string	$string	data
	 * @param	integer	$bufferSize	size for reading the data
	 * 
	 * @return	void
	 */
    public function finsert($handle, $string, $bufferSize = 16384)
   

	/*
	 * for zero-padding with a length of n
	 *  
	 * @param	mixed	$number
	 * @param	string	$format
	 * 
	 * @return	void
	 */
    public function format_number($number, $format)
    

	/*
	 * removes files and directories in a recursive way.
	 * 
	 * @param	string	$dir	real path
	 * 
	 * @return	void
	 */
    public function delTree($dir)
    

	/*
	 * cast from csv to html table
	 * 
	 * @param	string	$data	data values
	 * 
	 * @return	string
	 */
    public function castToHTML($data)
   


	/*
	 * cast from csv to html latex
	 * 
	 * @param	string	$data	data values
	 * 
	 * @return	string
	 */
    public function castToTex($data)
    

	/*
	 * cast from csv to array PHP
	 * 
	 * @param	string	$data	data values
	 * 
	 * @return	mixed
	 */
    public function castCsvToArray($data)
   

	/*
	 * cast from array PHP to csv
	 * 
	 * @param	string	$data	data values
	 * @param 	string	$separated	separated value
	 * @param 	string	$separated_decimal	separated decimal value
	 * 
	 * @return	string
	 */
    public function castArrayToCSV($data, $separated = "\t", $separated_decimal = ".")
    

	/*
	 * save data in file
	 * 
	 * @param	string	$filename	file name with real path.
	 * @param 	string	$data	data value
	 * 
	 * @return	void
	 */
    public static function setContentFile($filename, $data)
   

	/*
	 * get data in file
	 * 
	 * @param	string	$filename	file name with real path.
	 * 
	 * @return	string
	 */
    public static function getContentFile($filename)
    

	/*
	 * get number of scripts within a file.
	 * 
	 * @param	string	$filename	file name with real path.
	 * 
	 * @return	integer
	 */
    public static function getScriptsNumber($filename)
    

	/*
	 * get partial data in file
	 * 
	 * @param	string	$filename	file name with real path.
	 * @param	string	$maxbytes	size bytes
	 * 
	 * @return	string
	 */
    public static function getContentFilePart($filename, $maxbytes)
   

	/*
	 * get bytes size of directory.
	 * 
	 * @param	string	$file_directory	real path.
	 * 
	 * @return	string
	 */
    public function getDirSize($file_directory)
  

	/*
	 * set bytes size notation.
	 * 
	 * @param	string	$path	file name with real path.
	 * 
	 * @return	string
	 */
    public function filesize_formatted($path)
  

	/*
	 * get list of files and directories
	 * 
	 * @param	string	$base_directory_destine	real path.
	 * @param 	string	$filter	array with values
	 * 
	 * @return	mixed
	 */
    public function getListElementsDirectory1($base_directory_destine, $filter = array("txt"))
    

	/*
	 * get list of files and directories
	 * 
	 * @param	string	$base_directory_destine	real path.
	 * @param 	string	$filter	array with values
	 * 
	 * @return	mixed
	 */
    public function getListElementsDirectory($base_directory_destine, $filter = array("data"))
   

	/*
	 * get list of directories
	 * 
	 * @param	string	$base_directory_destine	real path.
	 * 
	 * @return	mixed
	 */
    public function getListDirectory($base_directory_destine)
   

	/*
	 * get process status
	 * 
	 * @param	integer	$pid	id of process
	 * 
	 * @return	string
	 */
    public function proc_get_status($pid)
    

	/*
	 * execute external process
	 * 
	 * @param	string	$cmd	line command
	 * 
	 * @return	mixed
	 */
    function runExternal($cmd)
    


    /**
     * Checks if a folder exist and return canonicalized absolute pathname (long version)
     *
     * @param string $folder
     *            the path being checked.
     * @return mixed returns the canonicalized absolute pathname on success otherwise FALSE is returned
     */
    function folder_exist($folder)

</pre>