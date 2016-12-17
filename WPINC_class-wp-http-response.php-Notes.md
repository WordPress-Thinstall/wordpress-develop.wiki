```php
interface NaiveHttpResponseInterface {
    public function __construct( $data = null, $status = 200, $headers = array() );
    public function get_headers();
    public function set_headers( $headers );
    public function header( $key, $value, $replace = true );
    public function get_status();
    public function set_status( $code );
    public function get_data();
    public function set_data( $data );
    public function jsonSerialize();
}
```