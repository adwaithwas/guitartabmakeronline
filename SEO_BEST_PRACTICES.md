# Search Engine Optimization (SEO) & Performance Best Practices

This document acts as an advanced search engine optimization (SEO), performance, and technical search ranking checklist to be loaded and executed by AI agents and developers for all web page constructions.

## SEO Checklist & Rules

### 1. Metadata and Title Primitives

- **Page Titles**: Must be between 50–60 characters. Each page must have a completely unique `<title>` tag. Start with primary, high-intent keywords first, followed by the brand name (e.g., `Guitar Tab Maker Online | Create & Export Sheet Music`).
- **Meta Descriptions**: Must be between 120–150 characters. Write high-conversion copy containing core keywords. Avoid duplicate descriptions across multiple pages.
- **Canonical Link**: Every page must have a `<link rel="canonical" href="https://example.com/current-page" />` to prevent search indexing penalties from duplicate URLs (e.g., query strings, trailing slashes).
- **Open Graph (OG) Tags**: Include basic social sharing tags:
  - `<meta property="og:title" content="..." />`
  - `<meta property="og:description" content="..." />`
  - `<meta property="og:image" content="..." />`
  - `<meta property="og:url" content="..." />`
  - `<meta property="og:type" content="website" />`
- **Twitter Cards**: Standardize on large summaries:
  - `<meta name="twitter:card" content="summary_large_image" />`
  - `<meta name="twitter:title" content="..." />`
  - `<meta name="twitter:description" content="..." />`
  - `<meta name="twitter:image" content="..." />`

### 2. Semantic Document Structure

- **Heading Hierarchy**: Exactly one `<h1>` per page. Subsections must follow logical hierarchy (`<h2>` for major topics, `<h3>` for subtopics, etc.) without skipping heading levels.
- **Semantic HTML5 Boundaries**: Leverage appropriate native boundaries to help crawlers parse content zones:
  - `<header>` for navigation and global page headers.
  - `<nav>` for site-wide or localized menus.
  - `<main>` enclosing the page's primary, unique content core.
  - `<article>` for independent, self-contained syndicatable items (e.g. blog posts, forum items).
  - `<section>` grouping related content under a heading.
  - `<footer>` containing corporate, legal, copyright, and global sitemap links.
- **Image alt attributes**: All `<img>` tags must feature detailed, descriptive `alt` tags. Purely decorative elements must contain `alt=""` and `role="presentation"`.
- **Text Link Descriptors**: Never use generic anchor text like "click here", "read more", or "learn more". Anchor text must be descriptive and contextual (e.g., `[Create custom guitar tabs](/tab-creator)`).

### 3. Core Web Vitals (Performance Optimization)

- **Largest Contentful Paint (LCP)**: Optimize above-fold images and styling to render critical assets in under 2.5 seconds:
  - Add `fetchpriority="high"` to main hero elements.
  - Avoid rendering major LCP blocks via slow, client-side JavaScript.
- **Cumulative Layout Shift (CLS)**: Retain 0.0 shift indicators:
  - Explicitly declare `width` and `height` properties on all graphics, widgets, and SVG icons.
  - Ensure dynamic components (e.g., banners, cookie notices) use overlays/drawers or have pre-reserved container heights.
- **Interaction to Next Paint (INP)**: Ensure UI latency is below 200ms by optimizing click and input event loops:
  - Break long, heavy JS threads using `requestIdleCallback` or web workers.
  - Render immediate optimistic feedback responses for all interactive gestures.

### 4. Structured Data (JSON-LD Schema)

Every primary page should expose relevant, structured schema metadata in the `<head>` using JSON-LD format.

- **Website Schema** (on the homepage):
  ```html
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "WebSite",
    "name": "Guitar Tab Maker Online",
    "url": "https://guitartabmakeronline.com",
    "potentialAction": {
      "@type": "SearchAction",
      "target": "https://guitartabmakeronline.com/search?q={search_term_string}",
      "query-input": "required name=search_term_string"
    }
  }
  </script>
  ```
- **Organization Schema**: Define company logo, official names, social profiles, and contact channels.
- **BreadcrumbList Schema**: Map nested user coordinates for search engine result snippet navigators:
  ```html
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "BreadcrumbList",
    "itemListElement": [{
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "https://guitartabmakeronline.com"
    }, {
      "@type": "ListItem",
      "position": 2,
      "name": "Tab Creator",
      "item": "https://guitartabmakeronline.com/tab-creator"
    }]
  }
  </script>
  ```

### 5. Indexing, Crawling & Sitemap Integrity

- **Sitemap.xml**: Maintain a complete, automated `sitemap.xml` file referencing all canonical indexable page URLs.
- **Robots.txt**: Provide clear instructions to search spiders in the root directory:
  ```text
  User-agent: *
  Allow: /
  Disallow: /api/
  Disallow: /admin/
  
  Sitemap: https://guitartabmakeronline.com/sitemap.xml
  ```
- **Index Blocks**: Use `<meta name="robots" content="noindex, nofollow" />` on dashboards, authentication boundaries, search result query pages, and duplicate content frames.
- **HTTP Status Codes**: Confirm that page errors return appropriate codes (e.g. `404` for missing records instead of redirects to hompages returning `200 OK`).
