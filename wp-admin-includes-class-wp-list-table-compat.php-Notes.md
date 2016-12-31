```php
interface AdminListTableCompatInterface {
    public function __construct( $screen, $columns = array() );
    protected function get_column_info();
    public function get_columns();
}
```