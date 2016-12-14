This seems like an isolated set of files so I'm going to document them together. I've probably also missed something... Trying to un-pick. This is just the interfaces, not any specific implementation detail. po.php has been omitted as I cannot find it included in the source code.

```php
interface TranslationEntryInterface {
    function key();
    function merge_with(&$other);
}

interface TranslationsStreamInterface {
    function setEndian($endian);
    function readint32();
    function readint32array($count);
    function substr($string, $start, $length)
    function strlen($string)
    function str_split($string, $chunk_size)
    function pos()
    function is_resource()
    function close()
    function read($bytes);
    function seekto($pos);
    function read_all();
}

interface TranslationsFileStreamInterface extends TranslationsStreamInterface {
    function feof();
}

interface TranslationStringReaderInterface extends TranslationsStreamInterface {
    function length();
}

interface TranslationsInterface {
    function add_entry($entry);
    function add_entry_or_merge($entry)
    function set_header($header, $value)
    function set_headers($headers)
    function get_header($header)
    function translate_entry(&$entry)
    function translate($singular, $context=null)
    function select_plural_form($count)
    function get_plural_forms_count()
    function translate_plural($singular, $plural, $count, $context = null)
    function merge_with(&$other)
    function merge_originals_with(&$other)
}

interface GetTextTranslationsInterface extends TranslationsInterface {
    function gettext_select_plural_form($count);
    function nplurals_and_expression_from_header($header);
    function make_plural_form_function($nplurals, $expression);
    function parenthesize_plural_exression($expression);
    function make_headers($translation);
}

interface MOInterface extends GetTextTranslationsInterface {
    public function get_filename();
    function import_from_file($filename)
    function export_to_file($filename)
    function export()
    function is_entry_good_for_export( $entry )
    function export_to_file_handle($fh)
    function export_original($entry)
    function export_translations($entry)
    function export_headers()
    function get_byteorder($magic)
    function import_from_reader($reader)
    function &make_entry($original, $translation)
}
```