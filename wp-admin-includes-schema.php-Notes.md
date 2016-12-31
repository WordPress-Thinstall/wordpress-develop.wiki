```php
interface AdminSchemaFacadeInterface {
    function wp_get_db_schema( $scope = 'all', $blog_id = null );
    function populate_options();
    function populate_roles();
    function populate_roles_160();
    function populate_roles_210();
    function populate_roles_230();
    function populate_roles_250();
    function populate_roles_260();
    function populate_roles_270();
    function populate_roles_280();
    function populate_roles_300();
    function install_network();
    function populate_network( $network_id = 1, $domain = '', $email = '', $site_name = '', $path = '/', $subdomain_install = false );
}
```