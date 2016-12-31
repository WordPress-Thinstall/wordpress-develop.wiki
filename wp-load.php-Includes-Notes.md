   * [x] wp-load.php
       * [x] wp-config.php (if this doesn't exist continue without) 
         * [x] wp-settings.php
            * [x] [`WPINC`/load.php][wpinc-load]
            * [x] [`WPINC`/default-constants.php][wpinc-defaultconstants]
            * [x] [`WPINC`/plugin.php][wpinc-plugin]
                * [x] [`__DIR__`/class-wp-hook.php][wpinc-class-wp-hook] (`WPINC`/plugin.php)
            * [x] ~~`WPINC`/version.php~~
            * [ ] ~~?`WP_CONTENT_DIR`/advanced-cache.php~~
            * [x] ~~`WPINC`/compat.php~~
            * [x] [`WPINC`/class-wp-list-util.php][wpinc-class-wp-list-util]
            * [x] [`WPINC`/functions.php][wpinc-functions]
                * [x] [`WPINC`/option.php][wpinc-option]
            * [x] [`WPINC`/class-wp-matchesmapregex.php][wpinc-class-wp-matchesmapregex]
            * [x] [`WPINC`/class-wp.php][wpincclasswp]
            * [x] [`WPINC`/class-wp-error.php][wpincclasswperror]
            * [x] [`WPINC`/pomo/mo.php][wpincpomomo]
                * [x] [`WPINC`/pomo/translations.php][wpincpomotranslations]
                * [x] [`WPINC`/pomo/streams.php][wpincpomostreams]
                * [x] [`WPINC`/pomo/entry.php][wpincpomoentry]
            * [x] ~~`WPINC`/class-phpass.php~~
            * [x] [`WPINC`/default-filters.php][wpincdefaultfilters]
            * [x] ?~~`WPINC`/class-wp-site-query.php~~
            * [x] ?~~`WPINC`/class-wp-network-query.php~~
            * [x] ?~~`WPINC`/ms-blogs.php~~
            * [ ] ?~~`WPINC`/ms-settings.php~~
                * [ ] ~~`WPINC`/class-wp-network.php~~
                * [ ] ~~`WPINC`/class-wp-site.php~~
                * [ ] ~~`WPINC`/ms-load.php~~
                * [ ] ~~`WPINC`/ms-default-constants.php~~
                * [ ] ~~?`WP_CONTENT_DIR`/sunrise.php~~
            * [x] [`WPINC`/l10n.php][wpincl10n]
            * [x] [`WPINC`/class-wp-locale.php][wpincclasswplocale]
            * [x] [`WPINC`/class-wp-locale-switcher.php][wpincclasswplocaleswitcher]
            * [x] [`WPINC`/class-wp-walker.php][wpincclasswpwalker]
            * [x] [`WPINC`/class-wp-ajax-response.php][wpincclasswpajaxresponse]
            * [x] [`WPINC`/formatting.php][wpincformatting]
            * [x] [`WPINC`/capabilities.php][wpinccapabilities]
            * [x] [`WPINC`/class-wp-roles.php][wpincclasswproles]
            * [x] [`WPINC`/class-wp-role.php][wpincclasswprole]
            * [x] [`WPINC`/class-wp-user.php][wpincclasswpuser]
            * [x] [`WPINC`/class-wp-query.php][wpincclasswpquery]
            * [x] [`WPINC`/query.php][wpincquery]
            * [x] [`WPINC`/date.php][wpincdate]
            * [x] [`WPINC`/theme.php][wpinctheme]
            * [x] [`WPINC`/class-wp-theme.php][wpincclasswptheme]
            * [x] [`WPINC`/template.php][wpinctemplate]
            * [x] [`WPINC`/user.php][wpincuser]
            * [x] [`WPINC`/class-wp-user-query.php][wpinc-class-wp-user-query]
            * [x] [`WPINC`/class-wp-session-tokens.php][wpinc]
            * [x] [`WPINC`/class-wp-user-meta-session-tokens.php][wpinc]
            * [x] [`WPINC`/meta.php][wpinc]
            * [x] [`WPINC`/class-wp-meta-query.php][wpinc]
            * [x] [`WPINC`/class-wp-metadata-lazyloader.php][wpinc]
            * [x] [`WPINC`/general-template.php][wpinc]
            * [x] [`WPINC`/link-template.php][wpinc]
            * [x] [`WPINC`/author-template.php][wpinc]
            * [x] [`WPINC`/post.php][wpinc]
            * [x] [`WPINC`/class-walker-page.php][wpinc]
            * [x] [`WPINC`/class-walker-page-dropdown.php][wpinc]
            * [x] [`WPINC`/class-wp-post-type.php][wpinc]
            * [x] [`WPINC`/class-wp-post.php][wpinc]
            * [x] [`WPINC`/post-template.php][wpinc]
            * [x] [`WPINC`/revision.php][wpinc]
            * [x] [`WPINC`/post-formats.php][wpinc]
            * [x] [`WPINC`/post-thumbnail-template.php][wpinc]
            * [x] [`WPINC`/category.php][wpinc]
            * [x] [`WPINC`/class-walker-category.php][wpinc]
            * [x] [`WPINC`/class-walker-category-dropdown.php][wpinc]
            * [x] [`WPINC`/category-template.php][wpinc]
            * [x] [`WPINC`/comment.php][wpinc]
            * [x] [`WPINC`/class-wp-comment.php][wpinc]
            * [x] [`WPINC`/class-wp-comment-query.php][wpinc]
            * [x] [`WPINC`/class-walker-comment.php][wpinc]
            * [x] [`WPINC`/comment-template.php][wpinc]
            * [x] [`WPINC`/rewrite.php][wpinc]
            * [x] [`WPINC`/class-wp-rewrite.php][wpinc]
            * [x] [`WPINC`/feed.php][wpinc]
            * [x] [`WPINC`/bookmark.php][wpinc]
            * [x] [`WPINC`/bookmark-template.php][wpinc]
            * [ ] ~~`WPINC`/kses.php~~ External library
            * [x] [`WPINC`/cron.php][wpinc]
            * [x] [`WPINC`/deprecated.php][wpinc]
            * [x] [`WPINC`/script-loader.php][wpinc]
                * [ ] [`WPINC`/class-wp-dependency.php][wpinc]
                * [ ] [`WPINC`/class.wp-dependencies.php][wpinc]
                * [ ] [`WPINC`/class.wp-scripts.php][wpinc]
                * [ ] [`WPINC`/functions.wp-scripts.php][wpinc]
                * [ ] [`WPINC`/class.wp-styles.php][wpinc]
                * [ ] [`WPINC`/functions.wp-styles.php][wpinc]
            * [x] [`WPINC`/taxonomy.php][wpinc]
            * [x] [`WPINC`/class-wp-taxonomy.php][wpinc]
            * [x] [`WPINC`/class-wp-term.php][wpinc]
            * [x] [`WPINC`/class-wp-term-query.php][wpinc]
            * [x] [`WPINC`/class-wp-tax-query.php][wpinc]
            * [x] [`WPINC`/update.php][wpinc]
            * [x] [`WPINC`/canonical.php][wpinc]
            * [x] [`WPINC`/shortcodes.php][wpinc]
            * [x] [`WPINC`/embed.php][wpinc]
            * [x] [`WPINC`/class-wp-embed.php][wpinc]
            * [x] [`WPINC`/class-oembed.php][wpinc]
            * [x] [`WPINC`/class-wp-oembed-controller.php][wpinc]
            * [x] [`WPINC`/media.php][wpinc]
            * [x] [`WPINC`/http.php][wpinchttp]
            * [x] [`WPINC`/class-http.php][wpincclasshttp]
                * [x] ~~`WPINC`/class-requests.php~~ External Library
            * [x] [`WPINC`/class-wp-http-streams.php][wpinc]
            * [x] [`WPINC`/class-wp-http-curl.php][wpinc]
            * [x] [`WPINC`/class-wp-http-proxy.php][wpinc]
            * [x] [`WPINC`/class-wp-http-cookie.php][wpinc]
            * [x] [`WPINC`/class-wp-http-encoding.php][wpinc]
            * [x] [`WPINC`/class-wp-http-response.php][wpinc]
            * [x] [`WPINC`/class-wp-http-requests-response.php][wpinc]
            * [x] [`WPINC`/class-wp-http-requests-hooks.php][wpinc]
            * [ ] [`WPINC`/widgets.php][wpinc]
            * [ ] [`WPINC`/class-wp-widget.php][wpinc]
            * [ ] [`WPINC`/class-wp-widget-factory.php][wpinc]
            * [ ] [`WPINC`/nav-menu.php][wpinc]
            * [ ] [`WPINC`/nav-menu-template.php][wpinc]
            * [ ] [`WPINC`/admin-bar.php][wpinc]
            * [x] [`WPINC`/rest-api.php][wpinc]
            * [ ] [`WPINC`/rest-api/class-wp-rest-server.php][wpinc]
            * [ ] [`WPINC`/rest-api/class-wp-rest-response.php][wpinc]
            * [ ] [`WPINC`/rest-api/class-wp-rest-request.php][wpinc]
            * [ ] [`WPINC`/rest-api/endpoints/class-wp-rest-controller.php][wpinc]
            * [ ] [`WPINC`/rest-api/endpoints/class-wp-rest-posts-controller.php][wpinc]
            * [ ] [`WPINC`/rest-api/endpoints/class-wp-rest-attachments-controller.php][wpinc]
            * [ ] [`WPINC`/rest-api/endpoints/class-wp-rest-post-types-controller.php][wpinc]
            * [ ] [`WPINC`/rest-api/endpoints/class-wp-rest-post-statuses-controller.php][wpinc]
            * [ ] [`WPINC`/rest-api/endpoints/class-wp-rest-revisions-controller.php][wpinc]
            * [ ] [`WPINC`/rest-api/endpoints/class-wp-rest-taxonomies-controller.php][wpinc]
            * [ ] [`WPINC`/rest-api/endpoints/class-wp-rest-terms-controller.php][wpinc]
            * [ ] [`WPINC`/rest-api/endpoints/class-wp-rest-users-controller.php][wpinc]
            * [ ] [`WPINC`/rest-api/endpoints/class-wp-rest-comments-controller.php][wpinc]
            * [ ] [`WPINC`/rest-api/endpoints/class-wp-rest-settings-controller.php][wpinc]
            * [ ] [`WPINC`/rest-api/fields/class-wp-rest-meta-fields.php][wpinc]
            * [ ] [`WPINC`/rest-api/fields/class-wp-rest-comment-meta-fields.php][wpinc]
            * [ ] [`WPINC`/rest-api/fields/class-wp-rest-post-meta-fields.php][wpinc]
            * [ ] [`WPINC`/rest-api/fields/class-wp-rest-term-meta-fields.php][wpinc]
            * [ ] [`WPINC`/rest-api/fields/class-wp-rest-user-meta-fields.php][wpinc]
            * [ ] ?~~`WPINC`/ms-functions.php~~
            * [ ] ?~~`WPINC`/ms-default-filters.php~~
            * [ ] ?~~`WPINC`/ms-deprecated.php~~
            * [ ] ?~~wp-content/mu-plugins/*~~
            * [x] `WPINC`/vars.php *(Mostly `wp_is_mobile()` setup and declaration)*
            * [ ] ?~~wp-content/plugins/*|loaded_plugins~~
            * [x] [`WPINC`/pluggable.php][pluggable]
            * [x] [`WPINC`/pluggable-deprecated.php][pluggabledep]
            * [ ] ~~`WP_LANG_DIR`/$locale.php~~
            * [ ] ?~~`STYLESHEETPATH`/functions.php~~
            * [ ] ?~~`TEMPLATEPATH`/functions.php~~
            * [ ] ?~~ms_site_check()~~
     
[wpinc-load]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_load.php-Notes
[wpinc-defaultconstants]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_default-constants.php-Notes
[wpinc-plugin]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_plugin.php-Notes
[wpinc-class-wp-hook]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_class-wp-hook.php-Notes
[wpinc-class-wp-list-util]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_class-wp-list-util.php-Notes
[wpinc-functions]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_functions.php-Notes
[wpinc-option]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_option.php-Notes
[wpinc-class-wp-matchesmapregex]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_class-wp-matchesmapregex.php-Notes
[wpincclasswp]: #notimplemented
[wpincclasswperror]: #notimplemented
[wpincpomomo]: #notimplemented
[wpincpomotranslations]: #notimplemented
[wpincpomostreams]: #notimplemented
[wpincpomoentry]: #notimplemented
[wpincdefaultfilters]: #notimplemented
[wpincl10n]: #notimplemented
[wpincclasswplocale]: #notimplemented
[wpincclasswplocaleswitcher]: #notimplemented
[wpincclasswpwalker]: #notimplemented
[wpincclasswpajaxresponse]: #notimplemented
[wpincformatting]: #notimplemented
[wpinccapabilities]: #notimplemented
[wpincclasswproles]: #notimplemented
[wpincclasswprole]: #notimplemented
[wpincclasswpuser]: #notimplemented
[wpincclasswpquery]: #notimplemented
[wpincquery]: #notimplemented
[wpincdate]: #notimplemented
[wpinctheme]: #notimplemented
[wpincclasswptheme]: #notimplemented
[wpinctemplate]: #notimplemented
[wpincuser]: #notimplemented

[wpinc-class-wp-user-query]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented

[wpinchttp]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_http.php-Notes
[wpincclasshttp]: #notimplemented

[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented
[wpinc]: #notimplemented

[pluggable]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_pluggable.php-Notes
[pluggabledep]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_pluggable-deprecated.php-Notes