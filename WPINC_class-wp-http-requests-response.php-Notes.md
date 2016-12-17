```php
interface NaiveHttpRequestResponseInterface {
    public function __construct( Requests_Response $response, $filename = '' );
    public function get_response_object();
    public function get_headers();
    public function set_headers( $headers );
    public function header( $key, $value, $replace = true );
    public function get_status();
    public function set_status( $code );
    public function get_data();
    public function set_data( $data );
    public function get_cookies();
    public function to_array();
}
```