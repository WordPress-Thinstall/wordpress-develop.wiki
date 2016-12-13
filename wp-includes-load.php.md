This is _**not**_ an interface the below are global functions but for the purpose of documenting and my sanity I'm going to preted that `WPINC/load.php` is not a lot of global functions.

```php
<?php

interface LoadInterface {
    public static function wp_get_server_protocol();
    public static function wp_unregister_GLOBALS();
    public static function wp_fix_server_vars();
    public static function wp_check_php_mysql_versions();
    public static function wp_favicon_request();
    public static function wp_maintenance();
    public static function timer_start();
    public static function timer_stop( $display = 0, $precision = 3 );
    public static function wp_debug_mode();
    public static function wp_set_lang_dir();
    public static function require_wp_db();
    public static function wp_set_wpdb_vars();
    public static function wp_using_ext_object_cache( $using = null );
    public static function wp_start_object_cache();
    public static function wp_not_installed();
    public static function wp_get_mu_plugins();
    public static function wp_get_active_and_valid_plugins();
    public static function wp_set_internal_encoding();
    public static function wp_magic_quotes();
    public static function shutdown_action_hook();
    public static function wp_clone( $object );
    public static function is_admin();
    public static function is_blog_admin();
    public static function is_network_admin();
    public static function is_user_admin();
    public static function is_multisite();
    public static function get_current_blog_id();
    public static function get_current_network_id();
    public static function wp_load_translations_early();
    public static function wp_installing( $is_installing = null );
    public static function is_ssl();
    public static function wp_convert_hr_to_bytes( $value );
    public static function wp_is_ini_value_changeable( $setting );
    public static function wp_doing_ajax();
    public static function is_wp_error( $thing );
}
```