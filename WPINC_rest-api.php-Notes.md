
```php
interface RestApiInterface {
    function register_rest_route( $namespace, $route, $args = array(), $override = false );
    function register_rest_field( $object_type, $attribute, $args = array() );
    function rest_api_init();
    function rest_api_register_rewrites();
    function rest_api_default_filters();
    function create_initial_rest_routes();
    function rest_api_loaded();
    function rest_get_url_prefix();
    function get_rest_url( $blog_id = null, $path = '/', $scheme = 'rest' );
    function rest_url( $path = '', $scheme = 'json' );
    function rest_do_request( $request );
    function rest_get_server();
    function rest_ensure_request( $request );
    function rest_ensure_response( $response );
    function rest_handle_deprecated_function( $function, $replacement, $version );
    function rest_handle_deprecated_argument( $function, $message, $version );
    function rest_send_cors_headers( $value );
    function rest_handle_options_request( $response, $handler, $request );
    function rest_send_allow_header( $response, $server, $request );
    function rest_output_rsd();
    function rest_output_link_wp_head();
    function rest_output_link_header();
    function rest_cookie_check_errors( $result );
    function rest_cookie_collect_status();
    function rest_parse_date( $date, $force_utc = false );
    function rest_get_date_with_gmt( $date, $force_utc = false );
    function rest_authorization_required_code();
    function rest_validate_request_arg( $value, $request, $param );
    function rest_sanitize_request_arg( $value, $request, $param );
    function rest_parse_request_arg( $value, $request, $param );
    function rest_is_ip_address( $ip );
    function rest_sanitize_boolean( $value );
    function rest_is_boolean( $maybe_bool );
    function rest_get_avatar_urls( $email );
    function rest_get_avatar_sizes();
    function rest_validate_value_from_schema( $value, $args, $param = '' );
    function rest_sanitize_value_from_schema( $value, $args );
}
```