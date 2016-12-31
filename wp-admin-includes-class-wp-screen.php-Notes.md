
```php
interface AdminScreenFacadeInterface {
    public static function get( $hook_name = '' );
    public function set_current_screen();
    public function in_admin( $admin = null );
    public static function add_old_compat_help( $screen, $help );
    public function set_parentage( $parent_file );
    public function add_option( $option, $args = array() );
    public function remove_option( $option );
    public function remove_options();
    public function get_options();
    public function get_option( $option, $key = false );
    public function get_help_tabs();
    public function get_help_tab( $id );
    public function add_help_tab( $args );
    public function remove_help_tab( $id );
    public function remove_help_tabs();
    public function get_help_sidebar();
    public function set_help_sidebar( $content );
    public function get_columns();
    public function get_screen_reader_content();
    public function get_screen_reader_text( $key );
    public function set_screen_reader_content( $content = array() );
    public function remove_screen_reader_content();
    public function render_screen_meta();
    public function show_screen_options();
    public function render_screen_options( $options = array() );
    public function render_meta_boxes_preferences();
    public function render_list_table_columns_preferences();
    public function render_screen_layout();
    public function render_per_page_options();
    public function render_view_mode();
    public function render_screen_reader_content( $key = '', $tag = 'h2' );
}
```