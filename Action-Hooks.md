### `wptw_after_head`
Action hook after `wp_head` to add scripts, styles or meta information to the head section of the theme.

***

### `wptw_before_header`
Action hook after the starting body tag. right before theme header markup.

***

### `wptw_after_header`
Action hook after the closing of theme header section. right before theme main content markup.

***

### `wptw_loop`
**@hooked: wptw_do_loop**

**_add_action( 'wptw_loop', 'wptw_do_loop', 10 );_**

Theme main action hook where standard WordPress look is hooked using `wptw_do_loop()` function.

***

### `wptw_sidebar`
**@hooked: wptw_do_sidebar**

**_add_action( 'wptw_sidebar', 'wptw_do_sidebar', 10 );_**

Theme main sidebar action hook where default sidebar is hooked using `wptw_do_sidebar()` function.

***
### `wptw_after_footer`
Action hook before the closing body tag. right after theme wp_footer action hook.