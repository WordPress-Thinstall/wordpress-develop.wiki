```php
interface HttpCookieInterface {
    public function __construct( $data, $requested_url = '' );
    public function test( $url );
    public function getHeaderValue();
    public function getFullHeader();
    public function get_attributes();
}
```