
```php
interface TaxonomyInterface {
    public function set_props( $object_type, $args );
    public function add_rewrite_rules();
    public function remove_rewrite_rules();
    public function add_hooks();
    public function remove_hooks();
}
```