```php
interface LocaleInterface {
    public function init();
    public function rtl_src_admin_notice();
    public function get_weekday($weekday_number);
    public function get_weekday_initial($weekday_name);
    public function get_weekday_abbrev($weekday_name);
    public function get_month($month_number);
    public function get_month_abbrev($month_name);
    public function get_meridiem($meridiem);
    public function register_globals();
    public function is_rtl();
    public function _strings_for_pot();
}
```