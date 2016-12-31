```php
interface PluggableDeprecatedFacadeInterface {
    function set_current_user($id, $name = '');
    function get_currentuserinfo();
    function get_userdatabylogin($user_login);
    function get_user_by_email($email);
    function wp_setcookie($username, $password = '', $already_md5 = false, $home = '', $siteurl = '', $remember = false);
    function wp_clearcookie();
    function wp_get_cookie_login();
    function wp_login($username, $password, $deprecated = '');
    public function __call( $name, $arguments );
    public static function __callStatic( $name, $arguments );
}
```