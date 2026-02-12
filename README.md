# Hugo Starter Kit

A minimal, monospace Hugo theme with dark mode toggle, blog posts, and daily journal support. Perfect for developers, writers, and anyone who appreciates clean, distraction-free design.

## Features

- **Clean & Minimal Design** - Monospace fonts with a focus on readability
- **Dark Mode Toggle** - Persistent theme preference with smooth transitions
- **Blog Posts** - Full-featured blog with pagination and list views
- **Journal Section** - Daily journal entries with archive view
- **Fully Responsive** - Mobile-first design that works everywhere
- **Social Links** - Configurable footer with social media icons
- **OpenGraph Support** - Perfect social media previews
- **Fast & Lightweight** - No JavaScript frameworks, minimal dependencies
- **Code Highlighting** - Beautiful syntax highlighting with copy button
- **SEO Friendly** - Semantic HTML and proper meta tags

## Prerequisites

- [Hugo](https://gohugo.io/installation/) v0.128.0 or higher (extended version recommended)
- Git (for installation via submodule)

## Quick Start

### Method 1: Using the Example Site (Recommended)

1. **Clone or download the theme:**
   ```bash
   git clone https://github.com/perpetrator1/hugo-starter-kit.git my-website
   cd my-website
   ```

2. **Copy the example site to your project root:**
   ```bash
   cp -r exampleSite/* .
   ```

3. **Start the Hugo development server:**
   ```bash
   hugo server -D --themesDir ../
   ```

4. **Open your browser to** `http://localhost:1313`

### Method 2: Add to Existing Hugo Site

1. **Navigate to your Hugo site directory:**
   ```bash
   cd my-hugo-site
   ```

2. **Add the theme as a Git submodule:**
   ```bash
   git submodule add https://github.com/perpetrator1/hugo-starter-kit.git themes/hugo-starter-kit
   ```

3. **Update your `hugo.toml` or `config.toml`:**
   ```toml
   theme = "hugo-starter-kit"
   ```

4. **Copy example content and configuration:**
   ```bash
   cp -r themes/hugo-starter-kit/exampleSite/content/* content/
   cp themes/hugo-starter-kit/exampleSite/hugo.toml hugo.toml
   ```

5. **Start the server:**
   ```bash
   hugo server -D
   ```

### Method 3: Fresh Hugo Site from Scratch

1. **Create a new Hugo site:**
   ```bash
   hugo new site my-website
   cd my-website
   ```

2. **Add the theme:**
   ```bash
   git init
   git submodule add https://github.com/perpetrator1/hugo-starter-kit.git themes/hugo-starter-kit
   ```

3. **Copy the example configuration:**
   ```bash
   cp themes/hugo-starter-kit/exampleSite/hugo.toml hugo.toml
   ```

4. **Copy example content:**
   ```bash
   cp -r themes/hugo-starter-kit/exampleSite/content/* content/
   ```

5. **Start developing:**
   ```bash
   hugo server -D
   ```

## Configuration

### Basic Settings

Edit `hugo.toml` in your site root:

```toml
baseURL = "https://yourdomain.com/"
languageCode = "en-us"
title = "Your Site Title"
theme = "hugo-starter-kit"

[pagination]
pagerSize = 10  # Number of posts per page

[markup]
  [markup.goldmark]
    [markup.goldmark.renderer]
      unsafe = true  # Allow raw HTML in markdown
```

### Theme Parameters

```toml
[params]
  # Homepage greeting (top-right corner)
  greeting = "HELLO"
  greetingEmoji = ":)"

  # Your tagline shown in the hero section
  tagline = "Developer, Designer & Writer"

  # Greeting text shown on single post pages
  singlePageGreeting = "Reading time"

  # Greeting text shown on list/archive pages
  listPageGreeting = "All Posts"

  # Year your site was established (shown in footer)
  since = 2025

  # Content section names (must match your content/ directory names)
  postsSection = "posts"      # Blog posts directory
  journalSection = "journal"  # Journal entries directory

  # About page filename (in content/)
  aboutPage = "about-me.md"

  # Default OG image for social sharing (absolute URL)
  defaultImage = "https://yourdomain.com/images/og-image.png"

  # Contact section description
  contactDescription = "Feel free to reach out via email or social media."
```

### Section Headings

Customize section titles on your homepage:

```toml
[params.sections]
  about = "ABOUT ME"
  journal = "RECENT THOUGHTS"
  recentPosts = "LATEST POSTS"
  contact = "GET IN TOUCH"
```

### License Information

```toml
[params.license]
  name = "MIT"
  url = "https://opensource.org/licenses/MIT"
```

### Social Links

Add your social media profiles (icons must exist in `/static/images/icons/`):

```toml
[[params.social]]
  name = "GitHub"
  url = "https://github.com/yourusername"
  icon = "github.svg"

[[params.social]]
  name = "Bluesky"
  url = "https://bsky.app/profile/yourusername.bsky.social"
  icon = "bluesky.svg"

[[params.social]]
  name = "Mastodon"
  url = "https://mastodon.social/@yourusername"
  icon = "mastodon.svg"

[[params.social]]
  name = "RSS"
  url = "/posts/index.xml"
  icon = "rss.svg"
```

### Contact Information

```toml
[[params.contact]]
  label = "Email"
  value = "hello@example.com"
  url = "mailto:hello@example.com"

[[params.contact]]
  label = "Telegram"
  value = "@username"
  url = "https://t.me/username"
```

## Content Structure

### Directory Layout

```
content/
├── _index.md           # Homepage content
├── about-me.md         # About page
├── posts/              # Blog posts
│   ├── _index.md       # Posts section config
│   └── my-post.md      # Individual post
└── journal/            # Journal entries
    ├── _index.md       # Journal section config
    └── entry-1.md      # Individual entry
```

### Creating Blog Posts

1. **Create a new post:**
   ```bash
   hugo new posts/my-first-post.md
   ```

2. **Edit the front matter:**
   ```yaml
   ---
   title: "My First Post"
   date: 2025-12-15
   description: "A brief description of your post"
   tags: ["hugo", "blogging"]
   draft: false
   ---
   ```

3. **Write your content in Markdown below the front matter**

### Creating Journal Entries

1. **Create a new journal entry:**
   ```bash
   hugo new journal/entry-$(date +%Y%m%d).md
   ```

2. **Edit the front matter:**
   ```yaml
   ---
   title: "Reflections on..."
   date: 2025-12-15
   ---
   ```

3. **Journal entries are typically shorter, more personal thoughts**

### Creating the About Page

Edit `content/about-me.md`:

```yaml
---
title: "About Me"
---

Your about content here...
```

## Customization

### Adding Custom CSS

1. **Create** `assets/css/custom.css` in your site root
2. **Add your custom styles**
3. **Create** `layouts/partials/extend_head.html`:
   ```html
   {{ $custom := resources.Get "css/custom.css" }}
   {{ if $custom }}
     <link rel="stylesheet" href="{{ $custom.Permalink }}">
   {{ end }}
   ```

### Adding Custom JavaScript

Create `layouts/partials/extend_footer.html`:

```html
<script>
  // Your custom JavaScript here
</script>
```

### Custom Icons

1. **Add SVG icons to** `static/images/icons/`
2. **Reference them in your configuration**
3. **Icons should be simple SVG files** (the theme applies colors automatically)

### Custom Fonts

The theme uses monospace fonts by default. To customize:

1. **Add font files to** `static/fonts/`
2. **Create a custom CSS file:**
   ```css
   @font-face {
     font-family: 'YourFont';
     src: url('/fonts/YourFont.woff2') format('woff2');
   }
   
   body {
     font-family: 'YourFont', monospace;
   }
   ```

### Custom Layouts

Override any template by creating the same file structure in your site's `layouts/` directory:

- `layouts/_default/single.html` - Single page template
- `layouts/_default/list.html` - List page template
- `layouts/index.html` - Homepage template
- `layouts/partials/header.html` - Header component

## Static Files

### Required Icons

The theme expects social media icons in `static/images/icons/`:

- `github.svg`
- `bluesky.svg`
- `mastodon.svg`
- `linkedin.svg`
- `instagram.svg`
- `rss.svg`

You can copy these from the theme's `exampleSite/static/images/icons/` directory.

### Images

Store your images in:
- `static/images/` - General images
- `content/posts/images/` - Post-specific images (referenced as `images/filename.jpg` in markdown)

## Building for Production

1. **Build your site:**
   ```bash
   hugo --minify
   ```

2. **Your site will be generated in the** `public/` **directory**

3. **Deploy the** `public/` **directory to your hosting provider:**
   - Netlify
   - Vercel
   - GitHub Pages
   - Cloudflare Pages
   - Any static hosting service

### Example: Deploy to GitHub Pages

1. **Create** `.github/workflows/hugo.yml`:
   ```yaml
   name: Deploy Hugo site to Pages

   on:
     push:
       branches: ["main"]
     workflow_dispatch:

   permissions:
     contents: read
     pages: write
     id-token: write

   jobs:
     build:
       runs-on: ubuntu-latest
       steps:
         - name: Checkout
           uses: actions/checkout@v4
           with:
             submodules: recursive
         
         - name: Setup Hugo
           uses: peaceiris/actions-hugo@v2
           with:
             hugo-version: 'latest'
             extended: true
         
         - name: Build
           run: hugo --minify
         
         - name: Upload artifact
           uses: actions/upload-pages-artifact@v2
           with:
             path: ./public

     deploy:
       environment:
         name: github-pages
         url: ${{ steps.deployment.outputs.page_url }}
       runs-on: ubuntu-latest
       needs: build
       steps:
         - name: Deploy to GitHub Pages
           id: deployment
           uses: actions/deploy-pages@v2
   ```

## Development

### Running Locally

```bash
# Development server with drafts
hugo server -D

# Production mode
hugo server

# With live reload on different port
hugo server -D -p 3000

# Verbose output for debugging
hugo server -D --verbose
```

### Theme Development

If you're modifying the theme itself:

1. **Clone the theme repository**
2. **Make your changes**
3. **Test with the example site:**
   ```bash
   cd exampleSite
   hugo server --themesDir ../..
   ```

## Troubleshooting

### Theme not found

**Issue:** `theme "hugo-starter-kit" not found`

**Solution:** Ensure the theme is in `themes/hugo-starter-kit/` and your config has `theme = "hugo-starter-kit"`

### Icons not displaying

**Issue:** Social icons not showing

**Solution:** Copy icon SVG files from `exampleSite/static/images/icons/` to your `static/images/icons/`

### Dark mode not working

**Issue:** Theme toggle not persisting

**Solution:** Ensure JavaScript is enabled and check browser console for errors

### Build errors

**Issue:** Hugo build fails

**Solution:**
- Check Hugo version: `hugo version` (must be ≥v0.128.0)
- Update Hugo to the latest version
- Run `hugo --verbose` to see detailed errors

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This theme is released under the MIT License. See [LICENSE](LICENSE) file for details.

## Credits

Created by [Muneer](https://njanmuneer.neocities.org/)

## Support

- **Issues:** [GitHub Issues](https://github.com/perpetrator1/hugo-starter-kit/issues)
- **Discussions:** [GitHub Discussions](https://github.com/perpetrator1/hugo-starter-kit/discussions)
