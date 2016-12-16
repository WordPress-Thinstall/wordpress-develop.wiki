```php
interface NaiveHttpCurlTransportInterface {
    public function request($url, $args = array());
    private function stream_headers( $handle, $headers );
    private function stream_body( $handle, $data );
    public static function test( $args = array() );
}
```