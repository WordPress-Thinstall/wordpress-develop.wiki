   * [x] wp-load.php
       * [x] wp-config.php (if this doesn't exist continue without) 
         * [x] wp-settings.php
            * [x] [`WPINC`/load.php][wpincload]
            * [x] [`WPINC`/default-constants.php][defaultconstants]
            * [x] [`WPINC`/plugin.php][wpincplugin]
                * [x] `__DIR__`/class-wp-hook.php (WPINC/plugin.php)
            * [x] ~~`WPINC`/version.php~~
            * [ ] ~~?`WP_CONTENT_DIR`/advanced-cache.php~~
            * [x] ~~`WPINC`/compat.php~~
            * [x] `WPINC`/class-wp-list-util.php
            * [x] [`WPINC`/functions.php][wpincfunctions]
                * [x] [`WPINC`/option.php][wpincoption]
            * [x] `WPINC`/class-wp-matchesmapregex.php
            * [x] `WPINC`/class-wp.php
            * [x] `WPINC`/class-wp-error.php
            * [x] `WPINC`/pomo/mo.php
                * [x] `WPINC`/pomo/translations.php
                * [x] `WPINC`/pomo/streams.php
                * [x] `WPINC`/pomo/entry.php
            * [x] ~~`WPINC`/class-phpass.php~~
            * [x] `WPINC`/default-filters.php
            * [x] ?`WPINC`/class-wp-site-query.php
            * [x] ?`WPINC`/class-wp-network-query.php
            * [x] ?~~`WPINC`/ms-blogs.php~~
            * [ ] ?~~`WPINC`/ms-settings.php~~
                * [ ] ~~`WPINC`/class-wp-network.php~~
                * [ ] ~~`WPINC`/class-wp-site.php~~
                * [ ] ~~`WPINC`/ms-load.php~~
                * [ ] ~~`WPINC`/ms-default-constants.php~~
                * [ ] ~~?`WP_CONTENT_DIR`/sunrise.php~~
            * [x] `WPINC`/l10n.php
            * [x] `WPINC`/class-wp-locale.php
            * [x] `WPINC`/class-wp-locale-switcher.php
            * [x] `WPINC`/class-wp-walker.php
            * [x] `WPINC`/class-wp-ajax-response.php
            * [x] `WPINC`/formatting.php
            * [x] `WPINC`/capabilities.php
            * [x] `WPINC`/class-wp-roles.php
            * [x] `WPINC`/class-wp-role.php
            * [x] `WPINC`/class-wp-user.php
            * [x] `WPINC`/class-wp-query.php
            * [x] `WPINC`/query.php
            * [x] `WPINC`/date.php
            * [x] `WPINC`/theme.php
            * [x] `WPINC`/class-wp-theme.php
            * [x] `WPINC`/template.php
            * [x] `WPINC`/user.php
            * [x] `WPINC`/class-wp-user-query.php
            * [x] `WPINC`/class-wp-session-tokens.php
            * [x] `WPINC`/class-wp-user-meta-session-tokens.php
            * [x] `WPINC`/meta.php
            * [x] `WPINC`/class-wp-meta-query.php
            * [x] `WPINC`/class-wp-metadata-lazyloader.php
            * [x] `WPINC`/general-template.php
            * [x] `WPINC`/link-template.php
            * [x] `WPINC`/author-template.php
            * [x] `WPINC`/post.php
            * [x] `WPINC`/class-walker-page.php
            * [x] `WPINC`/class-walker-page-dropdown.php
            * [x] `WPINC`/class-wp-post-type.php
            * [x] `WPINC`/class-wp-post.php
            * [x] `WPINC`/post-template.php
            * [x] `WPINC`/revision.php
            * [x] `WPINC`/post-formats.php
            * [x] `WPINC`/post-thumbnail-template.php
            * [x] `WPINC`/category.php
            * [x] `WPINC`/class-walker-category.php
            * [x] `WPINC`/class-walker-category-dropdown.php
            * [x] `WPINC`/category-template.php
            * [x] `WPINC`/comment.php
            * [x] `WPINC`/class-wp-comment.php
            * [x] `WPINC`/class-wp-comment-query.php
            * [x] `WPINC`/class-walker-comment.php
            * [x] `WPINC`/comment-template.php
            * [x] `WPINC`/rewrite.php
            * [x] `WPINC`/class-wp-rewrite.php
            * [x] `WPINC`/feed.php
            * [x] `WPINC`/bookmark.php
            * [x] `WPINC`/bookmark-template.php
            * [ ] ~~`WPINC`/kses.php~~ External library
            * [x] `WPINC`/cron.php
            * [x] `WPINC`/deprecated.php
            * [x] `WPINC`/script-loader.php
                * [ ] `WPINC`/class-wp-dependency.php
                * [ ] `WPINC`/class.wp-dependencies.php
                * [ ] `WPINC`/class.wp-scripts.php
                * [ ] `WPINC`/functions.wp-scripts.php
                * [ ] `WPINC`/class.wp-styles.php
                * [ ] `WPINC`/functions.wp-styles.php
            * [x] `WPINC`/taxonomy.php
            * [x] `WPINC`/class-wp-taxonomy.php
            * [x] `WPINC`/class-wp-term.php
            * [x] `WPINC`/class-wp-term-query.php
            * [x] `WPINC`/class-wp-tax-query.php
            * [x] `WPINC`/update.php
            * [x] `WPINC`/canonical.php
            * [x] `WPINC`/shortcodes.php
            * [x] `WPINC`/embed.php
            * [x] `WPINC`/class-wp-embed.php
            * [x] `WPINC`/class-oembed.php
            * [x] `WPINC`/class-wp-oembed-controller.php
            * [x] `WPINC`/media.php
            * [x] [`WPINC`/http.php][1]
            * [x] `WPINC`/class-http.php
                * [x] ~~`WPINC`/class-requests.php~~ External Library
            * [x] `WPINC`/class-wp-http-streams.php
            * [x] `WPINC`/class-wp-http-curl.php
            * [x] `WPINC`/class-wp-http-proxy.php
            * [x] `WPINC`/class-wp-http-cookie.php
            * [x] `WPINC`/class-wp-http-encoding.php
            * [x] `WPINC`/class-wp-http-response.php
            * [x] `WPINC`/class-wp-http-requests-response.php
            * [x] `WPINC`/class-wp-http-requests-hooks.php
            * [ ] `WPINC`/widgets.php
            * [ ] `WPINC`/class-wp-widget.php
            * [ ] `WPINC`/class-wp-widget-factory.php
            * [ ] `WPINC`/nav-menu.php
            * [ ] `WPINC`/nav-menu-template.php
            * [ ] `WPINC`/admin-bar.php
            * [x] `WPINC`/rest-api.php
            * [ ] `WPINC`/rest-api/class-wp-rest-server.php
            * [ ] `WPINC`/rest-api/class-wp-rest-response.php
            * [ ] `WPINC`/rest-api/class-wp-rest-request.php
            * [ ] `WPINC`/rest-api/endpoints/class-wp-rest-controller.php
            * [ ] `WPINC`/rest-api/endpoints/class-wp-rest-posts-controller.php
            * [ ] `WPINC`/rest-api/endpoints/class-wp-rest-attachments-controller.php
            * [ ] `WPINC`/rest-api/endpoints/class-wp-rest-post-types-controller.php
            * [ ] `WPINC`/rest-api/endpoints/class-wp-rest-post-statuses-controller.php
            * [ ] `WPINC`/rest-api/endpoints/class-wp-rest-revisions-controller.php
            * [ ] `WPINC`/rest-api/endpoints/class-wp-rest-taxonomies-controller.php
            * [ ] `WPINC`/rest-api/endpoints/class-wp-rest-terms-controller.php
            * [ ] `WPINC`/rest-api/endpoints/class-wp-rest-users-controller.php
            * [ ] `WPINC`/rest-api/endpoints/class-wp-rest-comments-controller.php
            * [ ] `WPINC`/rest-api/endpoints/class-wp-rest-settings-controller.php
            * [ ] `WPINC`/rest-api/fields/class-wp-rest-meta-fields.php
            * [ ] `WPINC`/rest-api/fields/class-wp-rest-comment-meta-fields.php
            * [ ] `WPINC`/rest-api/fields/class-wp-rest-post-meta-fields.php
            * [ ] `WPINC`/rest-api/fields/class-wp-rest-term-meta-fields.php
            * [ ] `WPINC`/rest-api/fields/class-wp-rest-user-meta-fiels.php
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
     
[1]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_http.php-Notes
[wpincload]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_load.php-Notes
[defaultconstants]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_default-constants.php-Notes
[wpincplugin]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_plugin.php-Notes
[wpincfunctions]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_functions.php-Notes
[wpincoption]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_option.php-Notes
[pluggable]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_pluggable.php-Notes
[pluggabledep]: https://github.com/WordPress-Thinstall/wordpress-develop/wiki/WPINC_pluggable-deprecated.php-Notes