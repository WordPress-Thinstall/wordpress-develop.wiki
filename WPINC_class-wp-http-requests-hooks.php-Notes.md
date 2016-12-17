```php
interface NaiveHttpRequestsHooksInterface {
    public function __construct( $url, $request );
    public function dispatch( $hook, $parameters = array() );
}
```