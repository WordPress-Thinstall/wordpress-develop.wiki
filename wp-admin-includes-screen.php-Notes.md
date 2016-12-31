```php
interface AdminScreenPublicInterface {
    function get_column_headers( $screen );
    function get_hidden_columns( $screen );
    function meta_box_prefs( $screen );
    function get_hidden_meta_boxes( $screen );
    function add_screen_option( $option, $args = array() );
    function get_current_screen();
    function set_current_screen( $hook_name = '' );
}
```