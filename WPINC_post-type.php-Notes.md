
```php
interface PostTypeInterface {
    public function set_props( $args );
    public function add_supports();
    public function add_rewrite_rules();
    public function register_meta_boxes();
    public function add_hooks();
    public function register_taxonomies();
    public function remove_supports();
    public function remove_rewrite_rules();
    public function unregister_meta_boxes();
    public function unregister_taxonomies();
    public function remove_hooks();
}
```