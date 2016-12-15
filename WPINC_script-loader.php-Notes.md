
```php
interface ScriptLoaderInterface {
    function wp_default_scripts( &$scripts );
    function wp_default_styles( &$styles );
    function wp_prototype_before_jquery( $js_array );
    function wp_just_in_time_script_localization();
    function wp_localize_jquery_ui_datepicker();
    function wp_style_loader_src( $src, $handle );
    function print_head_scripts();
    function print_footer_scripts();
    function _print_scripts();
    function wp_print_head_scripts();
    function _wp_footer_scripts();
    function wp_print_footer_scripts();
    function wp_enqueue_scripts();
    function print_admin_styles();
    function print_late_styles();
    function _print_styles();
    function script_concat_settings();
}
```
