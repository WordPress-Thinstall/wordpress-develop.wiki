```php
interface AdminMiscInterface {
    function got_mod_rewrite();
    function got_url_rewrite();
    function extract_from_markers( $filename, $marker );
    function insert_with_markers( $filename, $marker, $insertion );
    function save_mod_rewrite_rules();
    function iis7_save_url_rewrite_rules();
    function update_recently_edited( $file );
    function update_home_siteurl( $old_value, $value );
    function wp_reset_vars( $vars );
    function show_message($message);
    function wp_doc_link_parse( $content );
    function set_screen_options();
    function iis7_rewrite_rule_exists($filename);
    function iis7_delete_rewrite_rule($filename);
    function iis7_add_rewrite_rule($filename, $rewrite_rule);
    function saveDomDocument($doc, $filename);
    function admin_color_scheme_picker( $user_id );
    function wp_color_scheme_settings();
    function _ipad_meta();
    function wp_check_locked_posts( $response, $data, $screen_id );
    function wp_refresh_post_lock( $response, $data, $screen_id );
    function wp_refresh_post_nonces( $response, $data, $screen_id );
    function wp_heartbeat_set_suspension( $settings );
    function heartbeat_autosave( $response, $data );
    function wp_admin_canonical_url();
    function wp_page_reload_on_back_button_js();
}
```