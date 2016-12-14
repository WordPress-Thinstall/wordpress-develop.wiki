This is to document `WPINC/option.php` which is not an interface. I'm just using the concept to flesh out a high-level view of things.

 * Options
 * Transients
 * User Settings
 * Site Options
 * Network Options
 * Site Transients
 * Settings

```php
interface OptionsFacadeInterface {
    public static function get_option( $option, $default = false );
    public static function wp_protect_special_option( $option );
    public static function form_option( $option );
    public static function wp_load_alloptions();
    public static function wp_load_core_site_options( $site_id = null );
    public static function update_option( $option, $value, $autoload = null );
    public static function add_option( $option, $value = '', $deprecated = '', $autoload = 'yes' );
    public static function delete_option( $option );
    public static function delete_transient( $transient );
    public static function get_transient( $transient );
    public static function set_transient( $transient, $value, $expiration = 0 );
    public static function wp_user_settings();
    public static function get_user_setting( $name, $default = false );
    public static function set_user_setting( $name, $value );
    public static function delete_user_setting( $names );
    public static function get_all_user_settings();
    public static function wp_set_all_user_settings( $user_settings );
    public static function delete_all_user_settings();
    public static function get_site_option( $option, $default = false, $deprecated = true );
    public static function add_site_option( $option, $value );
    public static function delete_site_option( $option );
    public static function update_site_option( $option, $value );
    public static function get_network_option( $network_id, $option, $default = false );
    public static function add_network_option( $network_id, $option, $value );
    public static function delete_network_option( $network_id, $option );
    public static function update_network_option( $network_id, $option, $value );
    public static function delete_site_transient( $transient );
    public static function get_site_transient( $transient );
    public static function set_site_transient( $transient, $value, $expiration = 0 );
    public static function register_initial_settings();
    public static function register_setting( $option_group, $option_name, $args = array() );
    public static function unregister_setting( $option_group, $option_name, $deprecated = '' );
    public static function get_registered_settings();
    public static function filter_default_option( $default, $option, $passed_default );
}
```

> **Note** This is actually so many things... :cry: that it's in one file :disappointed: 