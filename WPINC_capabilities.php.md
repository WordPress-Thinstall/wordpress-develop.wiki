```php
interface CapabilitiesInterface {
    public function map_meta_cap( $cap, $user_id );
    public function function current_user_can( $capability );
    public function current_user_can_for_blog( $blog_id, $capability );
    public function author_can( $post, $capability );
    public function user_can( $user, $capability );
    public function wp_roles();
    public function get_role( $role );
    public function add_role( $role, $display_name, $capabilities = array() );
    public function remove_role( $role );
    public function get_super_admins();
    public function is_super_admin( $user_id = false );
    public function grant_super_admin( $user_id );
    public function revoke_super_admin( $user_id );
}
```