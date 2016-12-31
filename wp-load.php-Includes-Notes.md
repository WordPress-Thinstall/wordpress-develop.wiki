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
            * [x] [`WPINC`/class-wp.php][wpinc-class-wp]
            * [x] [`WPINC`/class-wp-error.php][wpinc-class-wp-error]
            * [x] [`WPINC`/pomo/mo.php][wpinc-pomo-mo]
                * [x] [`WPINC`/pomo/translations.php][wpinc-pomo-translations]
                * [x] [`WPINC`/pomo/streams.php][wpinc-pomo-streams]
                * [x] [`WPINC`/pomo/entry.php][wpinc-pomo-entry]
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
            * [x] [`WPINC`/l10n.php][wpinc-l10n]
            * [x] [`WPINC`/class-wp-locale.php][wpinc-class-wp-locale]
            * [x] [`WPINC`/class-wp-locale-switcher.php][wpinc-class-wp-localeswitcher]
            * [x] [`WPINC`/class-wp-walker.php][wpinc-class-wp-walker]
            * [x] [`WPINC`/class-wp-ajax-response.php][wpinc-class-wp-ajaxresponse]
            * [x] [`WPINC`/formatting.php][wpinc-formatting]
            * [x] [`WPINC`/capabilities.php][wpinc-capabilities]
            * [x] [`WPINC`/class-wp-roles.php][wpinc-class-wp-roles]
            * [x] [`WPINC`/class-wp-role.php][wpinc-class-wp-role]
            * [x] [`WPINC`/class-wp-user.php][wpinc-class-wp-user]
            * [x] [`WPINC`/class-wp-query.php][wpinc-class-wp-query]
            * [x] [`WPINC`/query.php][wpinc-query]
            * [x] [`WPINC`/date.php][wpinc-date]
            * [x] [`WPINC`/theme.php][wpinc-theme]
            * [x] [`WPINC`/class-wp-theme.php][wpinc-class-wp-theme]
            * [x] [`WPINC`/template.php][wpinc-template]
            * [x] [`WPINC`/user.php][wpinc-user]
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
[wpinc-class-wp]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_class-wp.php-Notes
[wpinc-class-wp-error]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_class-wp-error.php-Notes
[wpinc-pomo-mo]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/POMO-Notes
[wpinc-pomo-translations]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/POMO-Notes
[wpinc-pomo-streams]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/POMO-Notes
[wpinc-pomo-entry]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/POMO-Notes
[wpincdefaultfilters]: #notimplemented
[wpinc-l10n]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_l10n.php-Notes
[wpinc-class-wp-locale]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_class-wp-locale.php-Notes
[wpinc-class-wp-localeswitcher]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_class-wp-locale-switcher.php-Notes
[wpinc-class-wp-walker]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_class-wp-walker.php-Notes
[wpinc-class-wp-ajaxresponse]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_class-wp-ajax-response.php-Notes
[wpinc-formatting]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_formatting.php-Notes
[wpinc-capabilities]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_capabilities.php-Notes
[wpinc-class-wp-roles]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_class-wp-roles.php-Notes
[wpinc-class-wp-role]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_class-wp-role.php-Notes
[wpinc-class-wp-user]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_class-wp-user.php-Notes
[wpinc-class-wp-query]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_class-wp-query.php-Notes
[wpinc-query]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_query.php-Notes
[wpinc-date]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_date.php-Notes
[wpinc-theme]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_theme.php-Notes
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