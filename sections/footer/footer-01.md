# SG - Footer 01 — Documentation

* **Section Version:** 2.1.0

* **Compatibility:** Shopify Online Store 2.0 Themes (Standalone Section)

* **Section Group:** Footer

* **Dependencies:** Zero external libraries (Scoped CSS & Vanilla JS)

## 1. Overview

**SG - Footer 01** is a standalone, modular Shopify Online Store 2.0 footer section built with an asymmetric bento-card layout, an oversized brand wordmark showcase, native newsletter capture, mobile-responsive accordions, and a full utility bottom bar.

All CSS and JavaScript are strictly scoped to the section ID (`#sg-footer-{{ section.id }}`), ensuring zero conflicts with your theme's existing styles or third-party scripts.

## 2. Installation Guide

1. **Download & Extract:** Locate the `sg-footer-01.liquid` file from your StoreGains download package.

2. **Open Theme Code Editor:**

   * In your Shopify Admin, go to **Online Store > Themes**.

   * Click the **`...` (Actions)** menu on your active theme and select **Edit code**.

3. **Create the Section File:**

   * Open the **Sections** folder in the left sidebar and click **Add a new section**.

   * Name the file `sg-footer-01` (so it saves as `sections/sg-footer-01.liquid`).

   * Delete any default placeholder code, paste the complete `sg-footer-01.liquid` code, and click **Save**.

4. **Add to Your Storefront:**

   * Open the Shopify Theme Editor (**Customize**).

   * Scroll down to the **Footer** group in the left sidebar.

   * Click **Add section**, search for **SG - Footer 01**, and select it.

   * *(Optional)* Hide or remove your theme's default footer section to avoid duplicate footers.

> **Need step-by-step help?** Read our [How to Install a Section](../../getting-started/how-to-install.md) guide or book [Done-For-You Installation ($49)](https://storegains.com/done-for-you-installation/).

## 3. Block Architecture

The top grid supports up to **8 total modular cards** across **4 block types**. On desktop screens (`>= 990px`), the grid automatically assigns a wider `1.5fr` column to the **Newsletter & Socials** block regardless of its order, while all other blocks receive `1fr`.

### A. Newsletter & Socials (Limit: 1)

Captures email subscribers directly into your Shopify Customers list (`contact[tags] = newsletter`) and displays social media icon links.

* **Heading:** Card header text (Default: `STAY IN THE LOOP`).

* **Description:** Supporting subtext below the heading.

* **Email Placeholder:** Input placeholder text (Default: `Enter your email address`).

* **Submit Aria Label:** Accessibility label for screen readers (Default: `Subscribe`).

* **Success Message:** Confirmation message shown after valid submission.

* **Privacy Note:** Rich-text disclaimer with support for inline links to your Privacy Policy.

* **Show Social Icons:** Master toggle to show or hide the social icon row.

* **Social URLs:** Paste full profile URLs to automatically render icons for Instagram, TikTok, YouTube, X (Twitter), Facebook, Pinterest, and LinkedIn. Only fields with a URL entered will display on the storefront.

### B. Menu Column (Limit: 4)

Displays a Shopify navigation menu inside a bento card.

* **Heading:** Column title (Default: `EXPLORE`).

* **Select Menu:** Choose any menu configured under **Content > Menus** in your Shopify Admin.

* **Responsive Behavior:** Menu columns stay permanently open on desktop and automatically convert into collapsible accordions on mobile screens (`<= 767px`).

### C. Contact Info (Limit: 1)

Displays customer support details and a highlighted call-to-action link.

* **Heading:** Card title (Default: `GET IN TOUCH`).

* **Email:** Clickable `mailto:` email address.

* **Phone Number:** Optional clickable `tel:` phone number.

* **Address / Hours:** Multi-line text area for store hours or physical address.

* **CTA Link Text & URL:** Optional accent-colored action link anchored to the bottom of the card (e.g., `Contact Support ↗`).

### D. Custom Text (Limit: 2)

A flexible rich-text card ideal for brand statements, shipping highlights, or store guarantees.

* **Heading:** Card title (Default: `ABOUT US`).

* **Content:** Rich-text editor supporting bold, italics, paragraphs, and links.

## 4. Section Settings Reference

### Layout & Spacing

| Setting | Range / Options | Default | Description | 
| ----- | ----- | ----- | ----- | 
| **Max Container Width** | `1000px – 1600px` | `1400px` | Maximum width of the inner footer container. | 
| **Top Padding** | `30px – 140px` | `80px` | Top spacing (automatically scales to `65%` on mobile). | 
| **Bottom Padding** | `20px – 100px` | `40px` | Bottom spacing (automatically scales to `75%` on mobile). | 
| **Card Grid Gap** | `12px – 48px` | `20px` | Spacing between bento cards. | 
| **Card Border Radius** | `0px – 32px` | `16px` | Corner roundness for cards, inputs, and buttons. | 

### Colors (Light & Dark Ready)

| Setting | Default | Description | 
| ----- | ----- | ----- | 
| **Background Color** | `#09090b` | Main footer background and newsletter input background. | 
| **Card Surface Color** | `#121215` | Background color of individual bento cards and dropdowns. | 
| **Text Color** | `#fafafa` | Primary text color (muted text auto-generates at `72%` opacity). | 
| **Border Color** | `#27272a` | Borders for cards, dividers, inputs, and social icon pills. | 
| **Accent / Button Color** | `#e2ff31` | Submit button fill, hover highlights, and CTA link color. | 
| **Accent Text / Icon Color** | `#0a0a0a` | Icon/text color inside accent-filled buttons and hovered pills. | 

> **Light Mode Tip:** Set Background Color to `#ffffff`, Card Surface Color to `#f4f4f5`, Text Color to `#09090b`, and Border Color to `#e4e4e7`.

### Typography

| Setting | Range / Type | Default | Description | 
| ----- | ----- | ----- | ----- | 
| **Use Theme Default Font** | Checkbox | `Off` | When unchecked, loads **Plus Jakarta Sans** from Google Fonts. Check this box to inherit your theme's font and skip external font requests. | 
| **Column Heading Size** | `11px – 20px` | `13px` | Font size for uppercase card headings. | 
| **Body & Link Font Size** | `13px – 20px` | `15px` | Font size for menu links, descriptions, and contact info. | 

### Brand Logo & Wordmark

| Setting | Options / Range | Default | Description | 
| ----- | ----- | ----- | ----- | 
| **Brand Logo** | Image Picker | — | Optional store logo (lazy-loaded automatically). | 
| **Logo Position** | `Inline with Wordmark`, `Above Wordmark`, `Hidden` | `Inline` | Controls logo placement relative to the wordmark. | 
| **Logo Width** | `40px – 300px` | `120px` | Width of the uploaded logo image. | 
| **Show Oversized Wordmark** | Checkbox | `On` | Toggles the large brand wordmark showcase. | 
| **Wordmark Text** | Text | `STOREGAINS` | Large display brand name. | 
| **Wordmark Style** | `Animated Shimmer`, `Minimalist Outline`, `Subtle Solid` | `Animated Shimmer` | Visual rendering style of the wordmark. | 
| **Shimmer Effect Color** | Color Picker | `#e2ff31` | Highlight color sweeping across the wordmark in Shimmer mode. | 
| **Wordmark Scale** | `6vw – 18vw` | `12vw` | Fluid viewport-based font scaling (clamped between `40px` and `210px`). | 
| **Shimmer Speed** | `4s – 20s` | `10s` | Duration of one shimmer animation cycle. | 

### Bottom Bar & Features

* **Show Copyright:** Displays `© [Current Year] [Shop Name]. All rights reserved.`

* **Show Store Policies:** Automatically outputs links to all active policies configured in **Settings > Policies** (Privacy Policy, Refund Policy, Terms of Service, etc.).

* **Show Country/Region Selector:** Displays a currency/country dropdown when multiple countries/regions are enabled in **Shopify Markets**.

* **Show Language Selector:** Displays a language switcher when multiple languages are published in **Settings > Languages**.

* **Show Payment Icons:** Automatically renders SVG badges for all active payment gateways enabled in your store.

* **Show Back-to-Top Button:** Displays a circular button that smoothly scrolls to the top of the page (respects OS `prefers-reduced-motion` settings).

* **Show Credits / Text / Link Text / URL:** Optional attribution text and link in the bottom bar.

## 5. Troubleshooting & FAQs

### Why aren't the Country or Language selectors showing up?

Shopify only renders localization selectors when your store has more than one active country/market or published language. Verify your setup under **Settings > Markets** and **Settings > Languages** in your Shopify Admin.

### Why isn't the Shimmer animation moving on my screen?

For accessibility, the section automatically pauses continuous animations if your device or browser has Reduce Motion (`prefers-reduced-motion: reduce`) enabled.

### How do I change the payment icons?

Payment icons are pulled dynamically from `shop.enabled_payment_types`. To add or remove icons, update your accepted payment methods under **Settings > Payments** in your Shopify Admin.

## 6. Support & Licensing

* **License:** Lifetime unlimited use across personal and client Shopify stores. Reselling or redistributing the raw `.liquid` source file is prohibited. See full [License Terms](https://storegains.com/license/).

* **Support & Compatibility Fixes:** Need help or found a theme-specific conflict? Reach out to [support@storegains.com](mailto:support@storegains.com) or visit [Support & Contact](https://storegains.com/support-contact/).
