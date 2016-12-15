
```php
interface TermQueryInterface {
    public function parse_query( $query = '' );
    public function query( $query );
    public function get_terms();
}
```