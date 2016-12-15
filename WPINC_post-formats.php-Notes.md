
```php
interface PostFormatInterface {
    function get_post_format( $post = null );
    function has_post_format( $format = array(), $post = null );
    function set_post_format( $post, $format );
    function get_post_format_strings();
    function get_post_format_slugs();
    function get_post_format_string( $slug );
    function get_post_format_link( $format );
    function _post_format_request( $qvs );
    function _post_format_link( $link, $term, $taxonomy );
    function _post_format_get_term( $term );
    function _post_format_get_terms( $terms, $taxonomies, $args );
    function _post_format_wp_get_object_terms( $terms );
}
```