
```php
interface UserQueryInterface {
    public static function fill_query_vars( $args );
    public function prepare_query( $query = array() );
    public function query();
    public function get( $query_var );
    public function set( $query_var, $value );
    public function get_search_sql( $string, $cols, $wild = false ); // protected
    public function get_results();
    public function get_total();
}
```