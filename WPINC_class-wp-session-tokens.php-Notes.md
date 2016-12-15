covers `WPINC/class-wp-session-tokens.php` and `WPINC/class-wp-user-meta-session-tokens.php`

```php
interface SessionTokenFacadeInterface {
    final public static function get_instance( $user_id );
    final public function get( $token );
    final public function verify( $token );
    final public function create( $expiration );
    final public function update( $token, $session );
    final public function destroy( $token );
    final public function destroy_others( $token_to_keep );
    final public function is_still_valid( $session );
    final public function destroy_all();
    final public static function destroy_all_for_all_users();
    final public function get_all();
    public static function drop_sessions();
}
```
