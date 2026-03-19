## Overview

**Simple Share Buttons** is a lightweight WordPress plugin that adds collapsible social sharing buttons to posts, pages, and widgets via a shortcode. It supports nine sharing networks and uses no third-party tracking scripts. It is designed for minimal footprint, accessibility, and simple integration.

## What the Plugin Is

- **Type:** WordPress plugin (PHP + CSS + vanilla JavaScript)
- **Version:** 1.0.0
- **License:** GPL v2 or later
- **Author:** Chris Eggleston
- **Text domain:** `simple-share-buttons`

### Architecture

| Component       | File                   | Purpose                                                |
|----------------|------------------------|--------------------------------------------------------|
| Core plugin    | `simple-share-buttons.php` | Registration, shortcode, share URLs, icon rendering |
| Styles         | `style.css`            | Layout, colors, responsive breakpoints, accessibility   |
| Client script  | `script.js`            | Collapse/expand behavior, keyboard and click handling |

### Constants

- `SIMPLE_SHARE_VERSION` — Plugin version (used for cache busting)
- `SIMPLE_SHARE_PLUGIN_DIR` — Plugin directory path
- `SIMPLE_SHARE_PLUGIN_URL` — Plugin directory URL

---

## What the Plugin Does

### 1. Shortcode Rendering

Provides the `[simple_share]` shortcode. When used, it:

- Renders share buttons for the current post/page URL and title
- Uses the site URL and blog name when no post context exists

### 2. Supported Networks

| Network   | Share URL / Behavior                                   |
|-----------|---------------------------------------------------------|
| Facebook  | `facebook.com/sharer/sharer.php?u=URL`                  |
| Twitter   | `twitter.com/intent/tweet?url=URL&text=TITLE`           |
| Pinterest | `pinterest.com/pin/create/button/?url=URL&description=TITLE` |
| Tumblr    | `tumblr.com/widgets/share/tool`                         |
| LinkedIn  | `linkedin.com/sharing/share-offsite/?url=URL`           |
| Reddit    | `reddit.com/submit?url=URL&title=TITLE`                 |
| WhatsApp  | `wa.me/?text=TITLE URL`                                 |
| Telegram  | `t.me/share/url?url=URL&text=TITLE`                     |
| Email     | `mailto:?subject=TITLE&body=TITLE URL`                  |

All share links open in a new tab with `target="_blank"` and `rel="noopener noreferrer"`.

### 3. Collapsible UI

If `collapsed` &gt; 0:

- Only the first N network icons are shown
- Remaining icons are hidden with `share-icon-hidden`
- An expand toggle (three dots) reveals additional icons
- Toggle state is reflected in `aria-expanded`
- Uses CSS `.expanded` to show hidden icons

If `collapsed` is 0 or omitted: all icons are visible.

### 4. Asset Loading

- CSS and JS load only when the shortcode is used on a singular post/page
- `has_shortcode()` checks if `[simple_share]` exists in the current post content
- The shortcode handler also sets a global flag and enqueues assets
- Inline fallback styles ensure usable output if the stylesheet is delayed

### 5. Accessibility

- ARIA labels and titles on share links
- `aria-expanded` on the expand toggle
- Click outside to close
- Escape key closes the expanded state
- Focus moved back to toggle on Escape
- `aria-hidden` on decorative SVGs
- `prefers-reduced-motion` disables transitions when requested

---

## How to Use It

### Installation

1. Place the `simple-share-buttons` folder in `/wp-content/plugins/`
2. Activate via **Plugins** in the WordPress admin
3. Add the shortcode where you want share buttons

### Shortcode Syntax

```
[simple_share networks="NETWORKS" collapsed="N" button_color="HEX" size="SIZE"]
```

### Parameters

| Parameter      | Default                                  | Description                                                                 |
|----------------|------------------------------------------|-----------------------------------------------------------------------------|
| `networks`     | `facebook,twitter,pinterest,tumblr,email` | Comma-separated list of network slugs                                       |
| `collapsed`    | `0`                                      | Number of icons shown initially. `0` = show all; `> 0` = show first N only  |
| `button_color` | `#2563eb`                                | Hex color for button background; invalid values fall back to default        |
| `size`         | `medium`                                 | Accepted but not currently applied to output; reserved for future use      |

### Examples

**Basic — all default networks, no collapse**

```
[simple_share]
```

**Specific networks**

```
[simple_share networks="facebook,twitter,linkedin,email"]
```

**Collapsed: show 2, expand for the rest**

```
[simple_share collapsed="2"]
```

**Custom button color**

```
[simple_share button_color="#059669"]
[simple_share button_color="#7c3aed" networks="twitter,linkedin"]
```

**Full custom setup**

```
[simple_share networks="facebook,twitter,reddit,whatsapp,telegram,email" collapsed="3" button_color="#059669" size="large"]
```

### Placement Options

1. **Content editor** — Insert shortcode in posts or pages
2. **Theme template** — `<?php echo do_shortcode('[simple_share networks="facebook,twitter"]'); ?>`
3. **Widget / block** — Use a Shortcode block and paste `[simple_share]`
4. **PHP hook** — Use a filter/action hook that outputs shortcodes

---

## Technical Reference

### PHP Functions

| Function                      | Purpose                                                                 |
|------------------------------|-------------------------------------------------------------------------|
| `simple_share_enqueue_assets()` | Enqueues `style.css` and `script.js`                                 |
| `simple_share_maybe_enqueue()` | Enqueues assets for singular posts when shortcode is present         |
| `simple_share_get_links($url, $title)` | Returns array of network slugs → share URLs                      |
| `simple_share_get_icon($network)` | Returns SVG icon HTML for a network                            |
| `simple_share_get_network_name($network)` | Returns display name for a network                      |
| `simple_share_render_buttons($atts)` | Renders shortcode output; registered as `simple_share` handler |

### HTML Structure

```html
<div class="share-menu-container simple-share-wrapper [expanded]" style="--simple-share-color: #2563eb">
    <div class="share-menu">
        <a href="..." class="share-icon share-icon-{network}" ...>SVG</a>
        <!-- hidden when collapsed -->
        <a href="..." class="share-icon share-icon-hidden ...">SVG</a>
        <button type="button" class="share-icon expand-toggle" aria-expanded="false">...</button>
    </div>
</div>
```

### CSS Classes

- `.simple-share-wrapper` — Main wrapper
- `.share-menu-container` — Same wrapper (legacy)
- `.share-menu` — Flex container for icons
- `.share-icon` — Each share button or the expand toggle
- `.share-icon-{network}` — Per-network styling (e.g. `.share-icon-facebook`)
- `.share-icon-hidden` — Hidden until expanded
- `.expand-toggle` — The “more options” button
- `.expanded` — Shows hidden icons when present on wrapper

### JavaScript Behavior

- Uses event delegation: one document-level click handler and one keydown handler (scales to any number of shortcode instances)
- Click on `.expand-toggle` toggles `.expanded` on its parent container
- Click outside any `.share-menu-container` closes all expanded menus
- Escape key closes the expanded menu and refocuses its toggle

---

## Styling

### Defaults

- Circular buttons (40px, 36px on tablet, 32px on mobile)
- Background: `#2563eb` (blue), overridable via `button_color` shortcode parameter (sets `--simple-share-color` on wrapper)
- White icons, opacity change on hover
- Gap between icons: 12px
- High specificity (`!important`) to override theme styles

### Customization

**Via shortcode:** Use `button_color="#hex"` to set the background color per instance. The value is applied as a CSS variable `--simple-share-color` on the wrapper.

**Via theme CSS:**

```css
.simple-share-wrapper .share-icon {
    background: #your-color !important;
}

.simple-share-wrapper .share-icon:hover {
    opacity: 0.9;
}
```

The `size` attribute is accepted and sanitized but is not yet applied to the rendered HTML. Responsive sizing is handled via breakpoints in `style.css` (768px and 480px).

---

## File Structure

```
simple-share-buttons/
├── simple-share-buttons.php   # Main plugin logic, shortcode registration
├── includes/
│   └── networks.php           # simple_share_get_links, get_icon, get_network_name
├── templates/
│   └── share-buttons.php      # Shortcode output markup
├── style.css                  # Styles
├── script.js                  # Collapse behavior (event delegation)
├── README.md                  # User-facing docs
├── LICENSE                    # GPL v2
└── TECHNICAL-DOCUMENTATION.md # This document
```

---

## Extending the Plugin

To add a new network, edit [includes/networks.php](includes/networks.php):

1. **Share URL** — Add entry in `simple_share_get_links()` (slug → share URL).
2. **Icon** — Add SVG in `simple_share_get_icon()` (inline, not external).
3. **Display name** — Add label in `simple_share_get_network_name()`.
4. **Styling** — Optionally add `.share-icon-{slug}` rules in your theme.

Network slugs must match across these three functions.

---

## Browser Support

- Modern Chrome, Firefox, Safari, Edge
- Mobile Safari, Chrome Mobile

Uses standard DOM APIs and no special polyfills.

---

## Dependencies

- WordPress 5.0+ (for `has_shortcode`)
- No external libraries or CDNs

---

## Security

- `esc_url()` for share URLs
- `esc_attr()` for attributes
- `sanitize_html_class()` for size
- `sanitize_hex_color()` for button_color
- `urlencode()` for share parameters
- Direct access blocked via `ABSPATH` check
