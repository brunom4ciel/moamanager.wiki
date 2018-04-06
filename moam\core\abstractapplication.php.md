

abstract class AbstractApplication
{

    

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

    public static function setParameter($keyname, $value)
    {
        $_REQUEST[$keyname] = $value;
    }

    public static function getComponent()
    {
        return self::getParameter('component');
    }

    public function getController()
    {
        return self::getParameter('controller');
    }
}
