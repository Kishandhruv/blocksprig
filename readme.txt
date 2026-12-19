=== BlockSprig ===
Contributors: kishand01
Tags: blocks, gutenberg, testimonials, pricing table, faq
Requires at least: 6.5
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Add six Gutenberg blocks for testimonials, pricing tables, FAQs with optional schema, call-to-action banners, team profiles and recent posts.

== Description ==

Build a services page in the WordPress block editor. Compare plans, show customer reviews and answer common questions next to your signup button. Use any of the six BlockSprig blocks on its own or combine them on a page.

* **Testimonial Slider** - Display customer reviews in a carousel with optional autoplay, arrows and navigation dots.
* **Pricing Table** - Compare up to four plans side by side and highlight one with a custom badge and accent color.
* **FAQ Accordion** - Let visitors expand individual answers. Optionally include FAQPage structured data in JSON-LD.
* **CTA Banner** - Pair a headline and button with a background image. Choose between two layouts and adjust the overlay.
* **Team Grid** - Show photos, roles, biographies and social links in up to four columns.
* **Latest Posts Grid** - Show posts from one category or all categories. The grid updates as you publish.

Assets are only loaded on pages that use the blocks.

== Installation ==

1. Upload the plugin zip via Plugins → Add New → Upload Plugin.
2. Activate the plugin.
3. Find the blocks under the "BlockSprig" category in the block inserter.

== Frequently Asked Questions ==

= Do I need a page builder? =

No. Open the WordPress block editor, select the block inserter (+) and look for the BlockSprig category.

= Can I show posts from just one category? =

Yes. Select the Latest Posts Grid block and choose a category in the sidebar. You can also exclude the current post.

= Can I disable the FAQ schema? =

Yes. Toggle "Output FAQ schema" off in the block settings, or disable it site-wide with:
`add_filter( 'blocksprig_print_faq_schema', '__return_false' );`

= Where is the source code? =

The uncompiled JavaScript and styles are in the plugin's `src/` folder. To rebuild them, run `npm install` and then `npm run build` (uses @wordpress/scripts).

== Screenshots ==

1. Testimonial Slider illustration with a customer portrait, navigation arrows and slide indicators.
2. Pricing Table illustration with the featured plan highlighted in green.
3. FAQ Accordion illustration with three expandable questions.
4. Call-to-action banner illustration with a heading, supporting text and button.
5. Team Grid illustration with three member profiles.
6. Latest Posts Grid illustration with featured images and post summaries.

== Changelog ==

= 1.0.0 =
* Initial release.
