Most of the site is managed as a single page site (SPS). The main logic is implemented in the `Page` class defined in `htdocs/page.js`. The class in instantiated as the `page` global variable.

Subpage implementation normally includes two files. E.g. if a subpage is named `gate`, then two files `gate.html` and `gate.js` should be defined in `htdocs/`. Once the (sub) page is loaded the `gate_loaded` global function is invoked (if defined).

Common scripts are included in `htdocs/default.html`.

Authentication related routines are gathered in the `Auth` class, implemented in `htdocs/auth.js` and instantiated as `auth` global variable.