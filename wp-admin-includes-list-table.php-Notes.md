```php
interface AdminListTableFacadeInterface {
    function _get_list_table( $class, $args = array() );
    function register_column_headers($screen, $columns);
    function print_column_headers( $screen, $with_id = true );
}
```