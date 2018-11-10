https://developer.wordpress.org/, https://wp-kama.ru/handbook/wordpress
## **Template structure**

### Common WordPress template files

#### index.php
The main template file. It is required in all themes.
#### style.css
The main stylesheet. It is required in all themes and contains the information header for your theme.
#### rtl.css
The right-to-left stylesheet is included automatically if the website language’s text direction is right-to-left.
#### comments.php
The comments template.
#### front-page.php
The front page template is always used as the site front page if it exists, regardless of what settings on Admin > Settings > Reading.
#### home.php
The home page template is the front page by default. If you do not set WordPress to use a static front page, this template is used to show latest posts.
#### header.php
The header template file usually contains your site’s document type, meta information, links to stylesheets and scripts, and other data.
#### singular.php
The singular template is used for posts when single.php is not found, or for pages when page.php are not found. If singular.php is not found, index.php is used.
#### single.php
The single post template is used when a visitor requests a single post.
#### single-{post-type}.php
The single post template used when a visitor requests a single post from a custom post type. For example, single-book.php would be used for displaying single posts from a custom post type named book. The index.php is used if a specific query template for the custom post type is not present.
#### archive-{post-type}.php
The archive post type template is used when visitors request a custom post type archive. For example, archive-books.php would be used for displaying an archive of posts from the custom post type named books. The archive.php template file is used if the archive-{post-type}.php is not present.
#### page.php
The page template is used when visitors request individual pages, which are a built-in template.
#### page-{slug}.php
The page slug template is used when visitors request a specific page, for example one with the “about” slug (page-about.php).
#### category.php
The category template is used when visitors request posts by category.
#### tag.php
The tag template is used when visitors request posts by tag.
#### taxonomy.php
The taxonomy term template is used when a visitor requests a term in a custom taxonomy.
#### author.php
The author page template is used whenever a visitor loads an author page.
#### date.php
The date/time template is used when posts are requested by date or time. For example, the pages generated with these slugs:
http://example.com/blog/2014/
http://example.com/blog/2014/05/
http://example.com/blog/2014/05/26/
#### archive.php
The archive template is used when visitors request posts by category, author, or date. Note: this template will be overridden if more specific templates are present like category.php, author.php, and date.php.
#### search.php
The search results template is used to display a visitor’s search results.
#### attachment.php
The attachment template is used when viewing a single attachment like an image, pdf, or other media file.
#### image.php
The image attachment template is a more specific version of attachment.php and is used when viewing a single image attachment. If not present, WordPress will use attachment.php instead.
#### 404.php
The 404 template is used when WordPress cannot find a post, page, or other content that matches the visitor’s request.
## Template hierarchy
### Front Page display
1. **front-page.php** – Used for both “your latest posts” or “a static page” as set in the front page displays section of Settings → Reading.
2. **home.php** – If WordPress cannot find front-page.php and “your latest posts” is set in the front page displays section, it will look for home.php. Additionally, WordPress will look for this file when the posts page is set in the front page displays section.
3. **page.php** – When “front page” is set in the front page displays section.
4. **index.php** – When “your latest posts” is set in the front page displays section but home.php does not exist or when front page is set but page.php does not exist.
### Single Post
1. single-{post-type}-{slug}.php – (Since 4.4) First, WordPress looks for a template for the specific post. For example, if post type is product and the post slug is dmc-12, WordPress would look for single-product-dmc-12.php.
2. single-{post-type}.php – If the post type is product, WordPress would look for single-product.php.
3. single.php – WordPress then falls back to single.php.
4. singular.php – Then it falls back to singular.php.
5. index.php – Finally, as mentioned above, WordPress ultimately falls back to index.php.
### Single Page
1. custom template file – The page template assigned to the page. See get_page_templates().
2. page-{slug}.php – If the page slug is recent-news, WordPress will look to use page-recent-news.php.
3. page-{id}.php – If the page ID is 6, WordPress will look to use page-6.php.
4. page.php
5. singular.php
6. index.php
### Category
1. category-{slug}.php – If the category’s slug is news, WordPress will look for category-news.php.
2. category-{id}.php – If the category’s ID is 6, WordPress will look for category-6.php.
3. category.php
4. archive.php
5. index.php
### Tag
1. tag-{slug}.php – If the tag’s slug is sometag, WordPress will look for tag-sometag.php.
2. tag-{id}.php – If the tag’s ID is 6, WordPress will look for tag-6.php.
3. tag.php
4. archive.php
5. index.php
### Custom Taxonomies
1. taxonomy-{taxonomy}-{term}.php – If the taxonomy is sometax, and taxonomy’s term is someterm, WordPress will look for 2. taxonomy-sometax-someterm.php. In the case of post formats, the taxonomy is ‘post_format’ and the terms are ‘post-3. 3. 3. format-{format}. i.e. taxonomy-post_format-post-format-link.php for the link post format.
4. taxonomy-{taxonomy}.php – If the taxonomy were sometax, WordPress would look for taxonomy-sometax.php.
5. taxonomy.php
6. archive.php
7. index.php
### Custom Post Types
1. archive-{post_type}.php – If the post type is product, WordPress will look for archive-product.php.
2. archive.php
3. index.php
### Author display
1. author-{nicename}.php – If the author’s nice name is matt, WordPress will look for author-matt.php.
2. author-{id}.php – If the author’s ID were 6, WordPress will look for author-6.php.
3. author.php
4. archive.php
5. index.php
### Date
1. date.php
2. archive.php
3. index.php
### Search Result
1. search.php
2. index.php
### 404 (Not Found)
1. 404.php
2. index.php
### Attachment
1. {MIME-type}.php – can be any MIME type (For example: image.php, video.php, pdf.php). For text/plain, the following path is used (in order):
* text-plain.php
* plain.php
* text.php
2. attachment.php
3. single-attachment-{slug}.php – For example, if the attachment slug is holiday, WordPress would look for single-attachment-holiday.php.
4. single-attachment.php
5. single.php
6. singular.php
7. index.php
### Embeds
1. embed-{post-type}-{post_format}.php – First, WordPress looks for a template for the specific post. For example, if its post type is post and it has the audio format, WordPress would look for embed-post-audio.php.
2. embed-{post-type}.php – If the post type is product, WordPress would look for embed-product.php.
3. embed.php – WordPress then falls back to embed.php.
4. Finally, WordPress ultimately falls back to its own wp-includes/theme-compat/embed.php template.
## Template tags, conditional tags
### Template Tags
Template tags are used within themes to retrieve content from your database. The content could be anything from a blog title to a complete sidebar. Template tags are the preferred method to pull content into your theme because:

* they can print dynamic content;
* they can be used in multiple theme files; and
* they separate the theme into smaller, more understandable, sections.
#### What is a Template Tag?
https://developer.wordpress.org/themes/basics/template-tags/
#### Complete list of Template Tags
https://developer.wordpress.org/themes/references/list-of-template-tags/
### Conditional Tags

https://developer.wordpress.org/themes/basics/conditional-tags/

Conditional Tags can be used in your Template Files to alter the display of content depending on the conditions that the current page matches. They tell WordPress what code to display under specific conditions. Conditional Tags usually work with PHP if /else Conditional Statements.

The code begins by checking to see if a statement is true or false. If the statement is found to be true, the first set of code is executed. If it’s false, the first set of code is skipped, and the second set of code (after the else) is executed instead.

- is_home()
- is_front_page()
- is_admin()
- is_single()
- is_single('ID')
- ...

## Taxonomies, terms and post formats
https://developer.wordpress.org/themes/basics/categories-tags-custom-taxonomies/, 

https://wp-kama.ru/id_8218/taksonomii-v-wordpress.html
## Child theme concept
https://developer.wordpress.org/themes/advanced-topics/child-themes/

https://wp-kama.ru/id_6235/dochernie-temy-wordpress.html