# SG - Footer 02 — Documentation

**SG - Footer 02** is a standalone Shopify Online Store 2.0 footer section designed with zero JavaScript, strictly scoped CSS, and automatic Shopify font deduplication. It features a two-column modular layout with a native Shopify newsletter signup form, unlimited navigation and rich-text blocks, a customizable pill-style bottom bar, inline SVG social icons, and automatic payment badges.

* **Section Name in Theme Editor:** `SG - Footer 02`
* **Suggested Filename:** `sg-footer-02.liquid`
* **Compatibility:** Shopify Online Store 2.0 Themes
* **Dependencies:** None (100% Zero JavaScript, single `.liquid` file)
* **Live Demo:** <[https://demo.storegains.com/page](https://demo.storegains.com/pages/footer-02)>

## 1. Installation Guide

1. Download your `sg-footer-02.liquid` section file.
2. From your **Shopify Admin**, go to **Online Store → Themes**.
3. Click the **`...`** (three dots) next to your active OS 2.0 theme and select **Edit code**.
4. In the left sidebar, locate the **`sections/`** folder and click **Add a new section**.
5. Name the file `sg-footer-02.liquid` and click **Done**.
6. Delete any default placeholder code inside the new file, paste the complete **SG - Footer 02** code, and click **Save**.

## 2. Adding the Section to Your Storefront

1. In your **Shopify Admin**, click **Customize** to open the Shopify Theme Editor.
2. Scroll to the **Footer** group at the bottom of the left sidebar (or hide your theme's default footer section).
3. Click **Add section** and search for **`SG - Footer 02`**.
4. Click to add it, then customize the settings and blocks visually—no coding required.

## 3. Section Settings Reference

All visual, layout, and content controls are organized into clear groups inside the Shopify Theme Editor:

### Layout, Dimensions & Spacing

* **Section Dimensions:** Adjust **Container Width** (`50%–100%`), **Maximum Width** (`800px–1920px`), and **Minimum Height** (`100px–600px`).
* **Desktop Inner Spacing (Padding):** Independently set Top, Bottom, Left, and Right padding (`0px–100px`).
* **Desktop Outer Spacing (Margin):** Independently set Top, Bottom, Left, and Right margins (`0px–100px`). Leaving Left and Right margins at `0px` automatically centers the footer container.
* **Mobile Inner Spacing (Padding):** Set separate mobile Top/Bottom padding (`0px–60px`) and Left/Right padding (`0px–40px`).
* **Mobile Outer Spacing & Corners:** Set independent mobile Top/Bottom margins (`0px–60px`) and Top/Bottom corner radii (`0px–60px`).

### Background, Borders & Corners

* **Footer Background:** Choose between **Solid Color** or **Gradient** (`color_background`).
* **Border & Corner Radius:** Configure **Border Width** (`0px–10px`), **Border Color**, and desktop **Top/Bottom Corner Radius** (`0px–100px`) to create either a full-width or floating card look.

### Brand Title & Newsletter

* **Brand Title:** Enter your **Brand Name**, select a **Brand Font**, and set the **Brand Font Size** (`16px–60px`) and **Brand Color**.
* **Newsletter Copy:** Customize the **Newsletter Heading** (`12px–36px`) and **Newsletter Description** (`10px–20px`) along with their colors and font.
* **Newsletter Form Styling:**
  * Toggle **Enable Newsletter Form** on or off.
  * Edit the **Email Input Placeholder** and **Confirmation Message**.
  * Customize input font, background, text color, border color, corner radius (`0px–30px`), and submit button colors (background, icon, and hover background).
  * **Automatic Subscriber Tagging:** Built on Shopify's native customer form, new subscribers are automatically tagged with `newsletter` so they sync directly with Shopify Customers and connected email marketing apps.

### Column Typography

* **Column Headings:** Set the font, size (`10px–24px`), and color for all right-side column headings.
* **Navigation Links:** Set the font, size (`10px–20px`), default color, and hover color for menu links.

### Bottom Bar, Socials, Copyright & Payments

* **Bottom Bar Appearance:** Customize the **Top Divider Color**, choose a **Solid** or **Gradient** background, and adjust the **Bottom Bar Corner Radius** (`0px–100px` on desktop, automatically capped at `20px` on mobile for clean stacking) and **Horizontal Margin** (`0px–60px`).
* **Social Media Links:** Set default and hover icon colors, and individually toggle and link **Facebook**, **Instagram**, **YouTube**, **X / Twitter**, **Pinterest**, and **TikTok**. Icons only render when both the toggle is enabled and a URL is entered.
* **Copyright & Attribution:** Toggle **Display Copyright Text**. Leave **Custom Copyright Notice** blank to automatically display `© Current Year, Shop Name`. You can also toggle **Display Powered by Shopify** and style the copyright font, size (`10px–18px`), and color.
* **Payment Methods:** Toggle **Display Payment Badges** to automatically render your store's enabled Shopify payment icons.

## 4. Configuring Blocks (Right Column Grid)

The right side of the footer uses a responsive, auto-fitting grid that supports unlimited modular blocks:

* **Navigation Column (`menu`):** Enter a **Column Title** and select any menu from your Shopify Navigation (`link_list`).
* **Custom Text Column (`text_block`):** Enter a **Column Title** and add formatted content via **Rich Text** (ideal for store hours, support emails, phone numbers, or studio addresses). Includes per-block **Text Font** and **Text Color** overrides.

## 5. Performance & Accessibility Highlights

* **Zero JavaScript:** Runs purely on semantic HTML and scoped CSS, adding zero script overhead to your storefront.
* **Automatic Font Deduplication:** Built-in Liquid logic checks selected fonts across all font pickers so identical fonts only load once using `font-display: swap`.
* **Semantic & Accessible Markup:** Uses semantic `<footer>`, `<nav>`, `<h2>`, and `<h3>` elements, screen-reader labels for the newsletter input, accessible status/alert messages for form submissions, and `:focus-visible` keyboard states.

## 6. Troubleshooting & Quick Tips

* **Social icons aren't showing:** Make sure both the platform's **Show \[Platform\]** checkbox is checked and a valid URL is entered in the corresponding URL field.
* **Creating a floating rounded footer:** Set **Container Width** to `96%`, **Maximum Width** to `1440px`, **Top/Bottom Margin** to `24px`, **Left/Right Margin** to `0px`, and **Top/Bottom Corner Radius** to `24px`.
* **Best column balance:** For a clean, symmetrical desktop layout, use **3 blocks** in the right column (e.g., 2 Navigation Columns and 1 Custom Text Column).

## 7. License & Support

* **License:** One-time purchase with a lifetime, unlimited-use license for personal and client stores. Reselling, redistributing, or publicly sharing the raw `.liquid` source code is not permitted. Full terms: <https://storegains.com/license/>
* **Documentation:** <https://docs.storegains.com>
* **Support & Fixes:** [support@storegains.com](mailto:support@storegains.com)
* **Website:** <https://storegains.com>
