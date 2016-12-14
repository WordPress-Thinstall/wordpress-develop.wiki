```php
interface QueryUtilsInterface {
    function get_query_var( $var, $default = '' );
    function get_queried_object();
    function get_queried_object_id();
    function set_query_var( $var, $value );
    function query_posts($query);
    function wp_reset_query();
    function wp_reset_postdata();
    function is_archive();
    function is_post_type_archive( $post_types = '' );
    function is_attachment( $attachment = '' );
    function is_author( $author = '' );
    function is_category( $category = '' );
    function is_tag( $tag = '' );
    function is_tax( $taxonomy = '', $term = '' );
    function is_feed( $feeds = '' );
    function is_comment_feed();
    function is_front_page();
    function is_home();
    function is_page( $page = '' );
    function is_paged();
    function is_preview();
    function is_robots();
    function is_search();
    function is_single( $post = '' );
    function is_singular( $post_types = '' );
    function is_trackback();
    function is_404();
    function is_embed();
    function is_main_query();
    function have_posts();
    function in_the_loop();
    function rewind_posts();
    function the_post();
    function have_comments();
    function the_comment();
    function wp_old_slug_redirect();
    function setup_postdata( $post );

    // Date methods
    function is_year();
    function is_month();
    function is_day();
    function is_date();
    function is_time();
}
```