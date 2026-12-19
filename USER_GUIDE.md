# BlockSprig - User Guide

A step-by-step guide to installing BlockSprig and using every block. For developer documentation (build, hooks, architecture) see [README.md](README.md).

---

## Contents

1. [Requirements](#1-requirements)
2. [Installation](#2-installation)
3. [Finding the blocks](#3-finding-the-blocks)
4. [Testimonial Slider](#4-testimonial-slider)
5. [Pricing Table](#5-pricing-table)
6. [FAQ Accordion (with Google FAQ schema)](#6-faq-accordion)
7. [CTA Banner](#7-cta-banner)
8. [Team Grid](#8-team-grid)
9. [Latest Posts Grid](#9-latest-posts-grid)
10. [Styling options shared by all blocks](#10-styling-options-shared-by-all-blocks)
11. [Troubleshooting](#11-troubleshooting)
12. [Uninstalling](#12-uninstalling)

---

## 1. Requirements

| | Minimum |
|---|---|
| WordPress | 6.5 |
| PHP | 7.4 |
| Editor | Block editor (Gutenberg). Works with block themes and classic themes. |

No other plugins are needed.

## 2. Installation

### Option A: Upload the zip (recommended)
1. Download `blocksprig.zip` (from the GitHub **Releases** page, or create it with `npm run plugin-zip`).
2. In WordPress go to **Plugins → Add New Plugin → Upload Plugin**.
3. Choose the zip and click **Install Now**, then **Activate**.

### Option B: From source (developers)
```bash
cd wp-content/plugins
git clone https://github.com/Kishandhruv/blocksprig.git
cd blocksprig
npm install
npm run build
```
Then activate **BlockSprig - Blocks for the Block Editor** under **Plugins**.

> If you see the notice *"BlockSprig: build files are missing"*, the `npm run build` step was skipped.

## 3. Finding the blocks

1. Open any page or post in the editor.
2. Click the **+** (Block Inserter) in the top-left corner.
3. Scroll to the **BlockSprig** category, or type a block name (e.g. "pricing") in the search box.

You can also type `/` in an empty paragraph followed by the block name, e.g. `/faq`.

**Two places to edit every block:**
- **On the canvas:** click any text to type directly (titles, quotes, prices, …).
- **In the sidebar** (⚙ Settings icon, top-right): behaviour and layout options, colors, typography and spacing.

---

## 4. Testimonial Slider

Shows customer reviews one at a time with arrows and dots.

### Add and edit testimonials
1. Insert **Testimonial Slider**. It starts with two sample testimonials.
2. Click the quote, name and role text to replace them.
3. Click **Add testimonial** below the list to add more.
4. Use the small buttons above each testimonial to **move it up/down** or **remove** it.

> In the editor all testimonials are listed one below another so you can edit them. On the live site they become a slider.

### Sidebar settings (Slider settings)
| Setting | What it does |
|---|---|
| Autoplay | Slides change automatically. Pauses when a visitor hovers or focuses the slider. Turned off automatically for visitors who prefer reduced motion. |
| Interval (seconds) | Time between slides (2-15 s). |
| Show arrows | Previous / next buttons. |
| Show dots | One dot per testimonial. |

**Visitors can also** use the ← → keys when the slider is focused.

---

## 5. Pricing Table

Side-by-side plan cards with a highlighted "featured" plan.

### Step by step
1. Insert **Pricing Table**. It starts with three plans (Starter, Business, Agency).
2. Click to edit each plan's **name, currency, price, period and description**.
3. **Features:** click a feature to edit it, **+ Add feature** to add one, and **✕** to remove one.
4. **Button:** edit the button text on the card, and set the link in the **Button URL** field under the card.
5. **Featured plan:** switch on **Featured plan** under a card. It gets a colored border, is lifted slightly, and shows a **badge** (e.g. "Most popular") that you can edit.
6. **Add plan** (up to 4) / reorder / remove with the buttons above each card.

### Accent color
Sidebar → **Styles → Color → Accent color** changes the featured border, badge, check marks and buttons in one go.

On phones the plans stack vertically automatically.

---

## 6. FAQ Accordion

Questions that expand to show the answer. It can also tell Google about your FAQs, which may show them directly in search results.

### Step by step
1. Insert **FAQ Accordion**.
2. Type each **question** and **answer**. Answers support **bold**, *italic* and links.
3. **Add question** for more; reorder or remove with the buttons above each item.

### Sidebar settings (FAQ settings)
| Setting | What it does |
|---|---|
| Output FAQ schema (JSON-LD) | Adds Google's `FAQPage` structured data to the page. Leave on unless another SEO plugin already adds FAQ schema for this page. |
| Allow multiple open items | Off: opening one question closes the others. On: visitors can open several. |
| Open first item by default | First answer is visible when the page loads. |

### Check that Google sees your FAQ
1. Publish the page.
2. Open [Google Rich Results Test](https://search.google.com/test/rich-results) and enter the page URL.
3. You should see **FAQ** detected with your questions.

> Several FAQ blocks on the same page are combined into one FAQ list for Google, which is the format Google expects.

---

## 7. CTA Banner

A bold "call to action" section with a heading, text and a button.

### Step by step
1. Insert **CTA Banner**.
2. Edit the **heading**, **supporting text** and **button text** directly.
3. Sidebar → **Button**: set the **Button URL** and optionally **Open in new tab**.
4. **Layout** (toolbar icons above the block, or sidebar → Layout & background):
   - **Centered**: everything centered.
   - **Split**: text on the left, button on the right (stacks on phones).
5. **Background image:** sidebar → **Set background image** → pick from the Media Library.
6. **Overlay opacity:** darken the image so the text stays readable (0-90%).

**Tip:** use **Align → Full width** in the toolbar for an edge-to-edge banner. You can also use a gradient background under **Styles → Color**.

---

## 8. Team Grid

Team member cards with photo, name, role, short bio and social links.

### Step by step
1. Insert **Team Grid**. It starts with three sample members.
2. Click **Add photo** (or an existing photo) to choose an image from the Media Library.
3. Edit **name**, **role** and the optional **bio**.
4. Fill **LinkedIn URL** / **X / Twitter URL** under each card. Links only appear if filled in.
5. **Add member**, reorder or remove with the buttons above each card.

### Sidebar settings (Grid settings)
| Setting | Options |
|---|---|
| Columns | 1-4 on desktop (2 on tablets, 1 on phones automatically) |
| Image shape | Circle, Rounded, Square |

Tip: set the photo's **Alternative text** in the Media Library. It is used for accessibility.

---

## 9. Latest Posts Grid

Shows your latest blog posts automatically. New posts appear without editing the page.

### Step by step
1. Insert **Latest Posts Grid**. A live preview of your posts appears.
2. Configure it in the sidebar:

**Query**
| Setting | What it does |
|---|---|
| Number of posts | 1-24 |
| Category | All categories or one specific category |
| Order by | Newest, oldest, A→Z, Z→A, most commented, random |
| Exclude current post | When used on a single post, don't list that same post |

**Display**
| Setting | What it does |
|---|---|
| Columns | 1-4 (1 column on phones) |
| Show featured image / date / author / excerpt | Toggle each part of the card |
| Excerpt length (words) | 5-60 |

> The preview in the editor is not clickable. That's normal. Links work on the live site.

---

## 10. Styling options shared by all blocks

Every BlockSprig block supports the standard WordPress design tools in the sidebar **Styles** tab:

- **Color:** text, background (some blocks also gradients and link color).
- **Typography:** font size (and line height where it makes sense).
- **Dimensions:** padding and margin.
- **Align** (toolbar): wide or full width where supported.

Colors and font sizes come from your theme's palette, so the blocks match your site automatically.

---

## 11. Troubleshooting

| Problem | Solution |
|---|---|
| The **BlockSprig** category is missing | Make sure the plugin is activated. If installed from source, run `npm run build`. |
| "This block contains unexpected or invalid content" | Happens only if the block HTML was edited by hand in the Code editor. Click **Attempt Block Recovery**. |
| Slider doesn't slide in the editor | Expected. It only slides on the live site. Preview the page. |
| Slider doesn't slide on the live site | Needs at least 2 testimonials. Check for JavaScript errors from other plugins in the browser console (F12). |
| Google shows FAQ schema twice / warnings in Search Console | Another SEO plugin (Yoast, Rank Math) is also adding FAQ schema. Turn off **Output FAQ schema** in the block, or site-wide with the snippet in the README. |
| Latest Posts Grid shows "No posts found" | Check the selected category has published posts, and that **Exclude current post** isn't removing the only post. |
| Styles look different from the editor | Clear your caching plugin / CDN cache after updating the plugin. |

## 12. Uninstalling

1. **Plugins → Installed Plugins → BlockSprig → Deactivate**, then **Delete**.
2. BlockSprig stores no settings in the database, so nothing is left behind.

**Before you delete it:**
- Content from the Testimonial, Pricing, FAQ, CTA and Team blocks stays in your pages, but loses its styling and slider/accordion behaviour.
- The **Latest Posts Grid** shows nothing without the plugin, so replace it with WordPress's built-in **Latest Posts** or **Query Loop** block.
