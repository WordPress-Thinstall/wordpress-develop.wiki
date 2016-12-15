
```php
interface CommentQueryInterface {
    public function parse_query( $query = '' );
    public function query( $query );
    public function get_comments();
    public function get_search_sql( $string, $cols ); // protected access via __call
}
```