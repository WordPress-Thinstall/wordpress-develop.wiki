
```php
interface MetadataLazyloaderInterface {
    public function queue_objects( $object_type, $object_ids );
    public function reset_queue( $object_type );
    public function lazyload_term_meta( $check );
    public function lazyload_comment_meta( $check );
}
```