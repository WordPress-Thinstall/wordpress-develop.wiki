
```php
interface BookmarkInterface {
    function get_bookmark($bookmark, $output = OBJECT, $filter = 'raw');
    function get_bookmark_field( $field, $bookmark, $context = 'display' );
    function get_bookmarks( $args = '' );
    function sanitize_bookmark($bookmark, $context = 'display');
    function sanitize_bookmark_field( $field, $value, $bookmark_id, $context );
    function clean_bookmark_cache( $bookmark_id );
}
```