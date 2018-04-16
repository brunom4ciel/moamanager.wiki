Utils Class

<pre>

namespace moam\libraries\core\utils;

class Utils	
 	
 	
 	function convertArrayToHtmlTable($data)
 	 	 
	public function convertArrayToVector($data, $keyname)
	
	public function recortDataVector($data, $index_start = 0, $index_end = null)
 	
	function createSheetHtml($csv)	
 	
 	function createHTMLTableClassified($data, $vertical=1, $classifieds=false, $classified_line=false)
 	
 	function cutNum($num, $precision = 2)
 	
 	function createHTMLTable($data, $vertical=1, $classifieds=false, $classified_line=false)

 	public function createSelectList($id, $name, $data, $default='', $style='', $class='', $event='') 	
 	
 	/**
 	 * Changes permissions on files and directories within $dir and dives recursively
 	 * into found subdirectories.
 	 */
 	function chmod_r($dir, $dirPermissions, $filePermissions)
 		
 	function formatSize( $bytes )
 	
 	function getRAM($format_type)
 	 	
 	public function getFreeSpace($directory='/')
 	
 	public function finsert($handle, $string, $bufferSize = 16384) 
 	 	
 	public function format_number($number, $format)
 	
 	public function delTree($dir)
 	
 	//from CSV to array php
 	public function castToCSV($data)
 	 	
 	public function castToHTML($data)
 	 	
 	public function castToTex($data)
 	
 	public function castCsvToArray($data) 		
 	
 	public function castArrayToCSV($data, $separated="\t", $separated_decimal=".") 	 	
 	
 	public static function setContentFile($filename, $data)
 	
 	public static function getContentFile($filename)
 	
 	public static function getScriptsNumber($filename)
 	
 	public static function getContentFilePart($filename, $maxbytes)
 	
	public function getDirSize($file_directory)

	public function filesize_formatted($path)	

	public function getListElementsDirectory1($base_directory_destine, $filter=array("txt"))

	public function getListElementsDirectory($base_directory_destine, $filter=array("data"))	
	
	public function getListDirectory($base_directory_destine)	
	
	public function proc_get_status( $pid )

	function runExternal($cmd) 

	public function microtime_float()
		
	public function unique_key($user_id = 0)		
	
	/**
	 * Checks if a folder exist and return canonicalized absolute pathname (long version)
	 * @param string $folder the path being checked.
	 * @return mixed returns the canonicalized absolute pathname on success otherwise FALSE is returned
	 */
	function folder_exist($folder)
	

?>
</pre>