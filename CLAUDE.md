# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Site Overview

This is a Jekyll 4 blog for "Bruce 的玩具間 Blog", built by GitHub Actions and hosted on GitHub Pages. The site uses the Minima 3 theme (pinned to a GitHub commit in `Gemfile`) with customizations and supports multiple languages (primarily Traditional Chinese, some English and Japanese content).

## Development Commands

### Local Development Server

```bash
# Normal server with drafts
bundle exec jekyll server --drafts --config _config.yml,_config-dev.yml -P 4001

# With livereload for development
bundle exec jekyll server --livereload --drafts --config _config.yml,_config-dev.yml -P 4001 --incremental

# Force rebuild all and start with livereload
bundle exec jekyll build --drafts --config _config.yml,_config-dev.yml; bundle exec jekyll server --livereload --drafts --config _config.yml,_config-dev.yml -P 4001 --incremental
```

### Basic Jekyll Commands

```bash
bundle exec jekyll build     # Build site
bundle exec jekyll server    # Start development server (basic)
bundle install   # Install Ruby dependencies
```

## Site Architecture

### Content Structure

- **Posts**: Located in `_posts/` with date-based filename format (YYYY-MM-DD-title.md)
- **Pages**: Located in `_pages/` and project root (eg. now-tw.md, search.html, support-tw.md, ...)
- **Work Projects**: Special posts in `_posts/works/` subdirectory for portfolio items
- **Labels/Tags**: Tag pages auto-generated in `_labels/` collection, managed via `scripts/refresh_labels.rb`
- **Images**: Stored in `images/posts/` with organized naming convention

### Key Configuration

- **Theme**: Minima 3 (`minima:` key in `_config.yml`: skin, nav_pages, social_links, show_excerpts). Head additions go in `_includes/custom-head.html`
- **Markdown**: CommonMarkGhPages processor (vendored in `_plugins/jekyll_commonmark_ghpages.rb`, since the gem only supports Jekyll 3) with UNSAFE, SMART, FOOTNOTES options
- **Collections**: `_labels` collection for tag pages with permalink `/labels/:path`
- **Timezone**: Asia/Taipei
- **Plugins**: jekyll-feed, jekyll-seo-tag, jemoji, jekyll-redirect-from, jekyll-sitemap, plus the plugins the legacy GitHub Pages build enabled implicitly (jekyll-default-layout, jekyll-optional-front-matter, jekyll-readme-index, jekyll-relative-links, jekyll-titles-from-headings). Keep `_config.yml` and `_config-dev.yml` plugin lists in sync

### Tag Management System

- Use `site.tags` in templates to access all tags
- Create tag pages by adding files to `_labels/TAG_NAME.md`
- Use `ruby scripts/refresh_labels.rb` to batch create tag pages
- When removing tags, add `redirect_from:` config for SEO

### Multi-language Support

- Content categories: `tw`, `en`, `jp` for different languages
- RSS feed configured to include all language categories
- Primary language is Traditional Chinese (`tw`)

### Deployment

- Hosted on GitHub Pages, built and deployed by `.github/workflows/pages.yml` (Pages source: GitHub Actions)
- Deploy by pushing to master branch on https://github.com/ascendbruce/toyroom.bruceli.net
- Pull requests run the build job only (no deploy)

## Development Notes

- Development server runs on port 4001 to avoid conflicts
- Use `_config-dev.yml` overlay for development-specific settings
- Jekyll-feed plugin excluded in development for faster regeneration
- Drafts are included in development server for preview

## Content

### Posts

- Front matter: follow this example: _posts/2025-10-04-body-fat-smart-scales-inbody-tanita-comparison.md
- Filename/slug MUST be English: lowercase, hyphenated ASCII only (e.g. `2026-09-20-janat-ceylon-black-tea-iced-brewing.md`). `_config.yml` sets no site-wide `permalink`, so Jekyll's default `/:categories/:year/:month/:day/:title.html` turns the filename straight into the post URL — a Chinese filename produces a percent-encoded URL. The `title:` in front matter stays in the post's own language.
- Tags (a.k.a. labels):  Available tags can be found in _data/labels.yaml
- Main tags: Each article MUST fall into one (and only one) of following 4 main tags: #dev #productivity #商業理財 #life
- Normal tags: Can opitonally add normal labels
- Avoid using tags that didn't listed in _data/labels.yaml (a.k.a. hidden tags)

## Frequent Tasks

### Convert HTML to Markdown

1. When you start working on this task, first show me a message "CLAUDE.md Frequent Task identified: Convert HTML to Markdown"
2. Convert HTML content to Markdown equivalent (tool: https://codebeautify.org/html-to-markdown)
3. Format the Markdown content properly
4. Change file extension from `.html` to `.md`
5. Save images to `images/posts/` directory with appropriate naming
6. Git add your changes into stage

### Migrate a article from other source

Migrate post from an online post or local HTML file

1. When you start working on this task, first show me a message "CLAUDE.md Frequent Task identified: Migrate article from an online page"
2. **Extract content from source:**
   - For online URLs: Try WebFetch with https://freedium.cfd/URL or https://web.archive.org/web/URL
   - For local HTML files: Use Python with HTMLParser to extract article content
     - Extract h1-h4, p, li, blockquote tags
     - Preserve links and structure
     - Filter out Freedium notices and irrelevant content
3. **Find publication date:**
   - Search HTML for date patterns: `grep -i "published\|<time\|20[0-9][0-9]"`
   - Look for date in format like "November 21, 2016"
4. **Create Markdown post:**
   - Filename: `_posts/YYYY-MM-DD-slug.md` (use original publication date)
   - Front matter must include:
     - title: (article title)
     - excerpt: (brief summary from first paragraph)
     - category: [tw/en/jp]
     - tags: [main tag + optional normal tags from _data/labels.yaml]
   - Convert HTML to clean Markdown
   - Preserve heading hierarchy, lists, blockquotes, links
5. **Handle images (if any):**
   - Save to `images/posts/` with iso8601date-short-slug
   - Use subfolder if post contains more than 2 images
   - Use Jekyll's `{% link %}` tag for internal references
   - Use `![]()` syntax for image URLs
6. **Quality checks:**
   - Ensure Front matter meets standard (reference: _posts/2025-10-04-body-fat-smart-scales-inbody-tanita-comparison.md)
   - Use tags from _data/labels.yaml only
   - Each article MUST have exactly ONE main tag: dev, productivity, 商業理財, or life
7. **Git stage changes:** `git add _posts/YYYY-MM-DD-slug.md`

**Python extraction template for local HTML files:**
```python
python3 << 'EOF'
from html.parser import HTMLParser

class ArticleExtractor(HTMLParser):
    def __init__(self):
        super().__init__()
        self.content = []
        self.capture_text = False

    def handle_starttag(self, tag, attrs):
        if tag in ['h1', 'h2', 'h3', 'p', 'li', 'blockquote']:
            self.capture_text = True
            if tag == 'h1':
                self.content.append('\n# ')
            elif tag == 'h2':
                self.content.append('\n## ')
            # ... etc

    def handle_data(self, data):
        if self.capture_text and data.strip():
            self.content.append(data.strip())

    def get_content(self):
        return ''.join(self.content).strip()

with open('PATH_TO_HTML', 'r', encoding='utf-8') as f:
    parser = ArticleExtractor()
    parser.feed(f.read())
    print(parser.get_content())
EOF
```

Usage:
- `Migrate a article from other source: <URL or file path>`
- Example: `Migrate a article from other source: https://medium.com/@user/article`
- Example: `Migrate a article from other source: file:///Users/bruce/Downloads/article.html`
