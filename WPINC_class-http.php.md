```php
interface HttpClientInterface {
	public function request( $url, $args = array() );
	function normalize_cookies( $cookies );
	function browser_redirect_compatibility( $location, $headers, $data, &$options, $original );
	public function _get_first_available_transport( $args, $url = null );
	private function _dispatch_request( $url, $args );
	public function post($url, $args = array());
	public function get($url, $args = array());
	public function head($url, $args = array());
	function processResponse($strResponse);
	function processHeaders( $headers, $url = '' );
	function buildCookieHeader( &$r );
	function chunkTransferDecode( $body );
	public function block_request($uri);
	function parse_url( $url );
	function make_absolute_url( $maybe_relative_path, $url );
	function handle_redirects( $url, $args, $response );
	function is_ip_address( $maybe_ip );
}
```