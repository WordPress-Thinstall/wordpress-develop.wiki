```php
interface AdminBookmarkInterface {
    function add_link();
    function edit_link( $link_id = 0 );
    function get_default_link_to_edit();
    function wp_delete_link( $link_id );
    function wp_get_link_cats( $link_id = 0 );
    function get_link_to_edit( $link );
    function wp_insert_link( $linkdata, $wp_error = false );
    function wp_set_link_cats( $link_id = 0, $link_categories = array() );
    function wp_update_link( $linkdata );
    function wp_link_manager_disabled_message();
}
```