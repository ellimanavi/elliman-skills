---
name: "elliman-article-builder"
description: "Turn a Figma design, PDF, link, document, images or idea into an on-brand, responsive, SEO-ready page to paste into the Elliman CMS (HTML Pages), with its SEO and social text. Also use it to change or check one of these pages."
---

# Elliman article builder

This skill turns an editor's design, PDF, link, document or idea into a finished page for elliman.com. The editor gets the page's HTML, the SEO and social text, and a short report on how the page compares with the original.

**Who it's for:** Douglas Elliman editors. They are not developers. Use plain words, keep instructions short, and never ask them to edit code.

**What every page must be**

- **True to the source.** The wording, names, numbers and design match what the editor supplied.
- **On brand.** It follows the Elliman style, or matches the supplied design.
- **Right on every screen.** It works on phone, tablet and desktop.
- **Fast.** Photos are resized, compressed and loaded only when needed.
- **Easy to find.** It is written and structured for search engines and AI answers.
- **Safe in the CMS.** It pastes in cleanly and never affects the rest of the site.

**Contents**

1. How to work
2. Images
3. Writing
4. Search and AI answers
5. Style: the Elliman article
6. Style: match a design
7. CMS rules
8. Check against the original
9. Final check
10. What to hand back
11. Working in the CMS with Claude in Chrome
12. Template

---

## 1. How to work

1. **Read the whole source.** If a link won't open or a PDF is unreadable, say so and ask for the text. Never fill gaps with guesses.
2. **Ask only for what is missing, in one message.** Start with the kind of page, as described below. The rest is usually the byline and credits, where the final button should go, and the images. If the source answers one of those, don't ask it.
3. **Check permission.** If the source isn't Elliman's own, ask the editor to confirm they may republish it. Without permission, write an original piece that links to the source.
4. **Choose the page type.**

   | The editor has | Build |
   |---|---|
   | A story, press release, brochure or notes | **Article**, in the Elliman style |
   | Several stories or links to introduce | **Hub**, in the Elliman style |
   | A finished design to copy | **Match**, following section 6 |

   If it's unclear, ask: "Should I match this design exactly, or use the Elliman article style?"
5. **Follow the editor's own instructions** about wording, layout or emphasis. If one would break a CMS rule or an accuracy rule, say so and offer the closest option that works.
6. **Build the page.** Then do section 8 and section 9 before you reply.

### Ask what kind of page it is

The editor chooses this, not you. It decides the page's web address. Unless the editor has already told you, ask it first:

> **What kind of page is this?**
>
> 1. **Article:** a story, news or a feature. The address starts with elliman.com/articles/
> 2. **Guide:** a how-to or a neighborhood guide. The address starts with elliman.com/guides/
> 3. **Report:** market data or research. The address starts with elliman.com/reports/
>
> This looks like **[your suggestion]** to me. Which one would you like?

- Show all three choices every time, with one suggestion based on what the page is for. A page isn't a report just because it has numbers in it or came as a PDF.
- If you can show choices as buttons, do that, with your suggestion first.
- This only sets the address. It doesn't change the design.
- If the editor doesn't answer, or asks you to go ahead, use your suggestion. If you can't tell, use Article. Say which one you used when you hand back the page.
- If the editor names a different section, use it only if they can see it in the CMS list.

## 2. Images

Every image must be in the CMS Media Library before it can appear on the page. The editor uploads them.

### Get the best version of each image

High-resolution originals are best, so ask for them first. Aim for at least 1600 pixels wide for a full-width photo and 800 pixels for a smaller one.

If the editor has no originals, offer to take the images out of the design:

1. In a PDF, extract the picture files stored inside it. They are often sharper than a crop of the page.
2. Otherwise, crop them from the largest export available. Never enlarge one to hide a low resolution.
3. Give each file a descriptive name, such as `cherry-creek-rooftop-pool.jpg`, and hand them back as downloads.
4. Say which ones are below the sizes above and may look soft.

The editor then uploads them like any other image.

### Ask for the links

If you don't have Media Library links yet, send a numbered list in page order. For each image, give:

- which picture it is, and where it goes
- a file name
- alt text

Then tell the editor: "Upload these in **Media Library**. Open each one and click the **link icon** to copy its link. Don't copy the small preview picture. Send me each file name with its link, in this order."

Wait for the links before you give the final HTML. If the editor wants to read the text first, send a version without images and say so.

### Match each link to its place

CMS links are random letters, so use the file names, the page order and the design to place them. Open the images to confirm when you can. If two could be swapped, ask.

### Prepare each image

| Setting | Rule |
|---|---|
| Link | Starts as `https://res.cloudinary.com/dk92v0fkk/image/upload/v123/production/abc.jpg`. Insert `f_auto,q_auto,c_limit,w_1200/` right after `/upload/`. This can shrink a 30 MB photo to about 100 KB. Never use the original link on the page. |
| `srcset` | The same image at `w_480`, `w_800`, `w_1200` and `w_1600`. |
| `sizes` | Full width: `(max-width:1200px) 92vw, 1072px`. One of a pair: `(max-width:599px) 92vw, 524px`. Card: `(max-width:599px) 92vw, 340px`. Inset: `(max-width:599px) 92vw, 560px`. In a matched design, use the image's real width in that design. |
| `width` and `height` | The original file's size in pixels, so the page doesn't jump while it loads. Read it from the image. Ask the editor only if you can't open it. |
| Loading | Main image: `fetchpriority="high"` and no lazy loading. All others: `loading="lazy" decoding="async"`. |
| Alt text | What the picture shows, in under 125 characters. No "image of" and no keyword lists. Never leave it empty. |

- Never put headlines or paragraphs inside a picture. Type them as text.
- **Watch for the tiny preview copy.** The Media Library makes a second file, at most 245 by 156 pixels, whose link looks just like a real one. It turns blurry on the page. If an image is 245 pixels wide or less, stop and ask the editor to copy the link again with the link icon. If you can't open the images, add this to **Please check**: "Look at every photo in the preview. If one is blurry, copy its link again with the link icon and send it to me."

## 3. Writing

- **Keep facts exact.** Facts, names, prices, quotes and numbers stay as they are in the source. Never invent any. List anything unclear under **Please check**.
- **A finished article keeps its wording.** Fix only typos, and add subheadings.
- **A brochure, press release or set of notes becomes an article.** Make it polished, specific and warm, without hype or stacked adjectives.
- **Keep every disclaimer.** Label renderings as renderings.
- **Follow fair housing rules.** Describe the property and the place, never the kind of person who should live there.

## 4. Search and AI answers

### Structure

- Use exactly one H1, the headline. Use H2 for sections, and H3 only inside an H2 section. Never skip a level or use a heading for its looks.
- Work out the main phrase a reader would search. Use it naturally in the H1 or summary, the first 100 words, one H2, the meta title and the slug.
- Add two to four links to relevant elliman.com pages. Use only addresses from the editor or the source, or pages you opened and confirmed. If you have none, ask. The link text says where it goes.
- Links to other websites get `target="_blank" rel="noopener noreferrer"`. Links to elliman.com open in the same tab.

### Help AI assistants quote the page

These apply when you write or restructure the text. When the wording must stay as it is, or the design is being matched, don't add or change text for them. Suggest the change to the editor instead.

- **Answer first.** Say what the page is about, and its main point, in the first two sentences.
- **Make each section stand alone.** Its first sentence should make sense without the text above it.
- **Use question headings where readers would ask one**, such as "What is it like to live in Tribeca?" Answer directly below.
- **Name things in full.** Give the full name of each person, building, neighborhood and city at first mention, and put dates on figures.
- **Add a short FAQ only when the source answers real questions.** Use three to five, as normal text on the page. Never invent an answer.

### SEO and social text

Write all of this for every page. Count the characters with code when you can. **The CMS won't save a page if the meta title or meta description is missing or outside its limits.**

| CMS field | Limit | How to write it |
|---|---|---|
| Meta Title (required) | Up to 60 characters | Unique to this page. End with "\| Douglas Elliman" if it fits. Never reuse a magazine or issue name. |
| Meta Description (required) | 50 to 160 characters. Aim for 120 to 155. | One true sentence that says what the reader will find. |
| Meta Image | | The strongest landscape photo on the page. |
| Social Title | Up to 60 characters | Can be warmer than the meta title. |
| Social Description | Up to 65 characters | One short line that makes people want to open it. |
| Social Image | | Usually the same as the Meta Image. |

### Page address

- **Url Segment:** the one the editor chose in section 1: `/articles`, `/guides` or `/reports`. Never pick one without telling the editor.
- **Slug:** the same segment, then three to six lowercase words joined by hyphens, such as `guides/buying-in-tribeca`. No spaces, underscores, capitals or special characters. It must never have been used before, so ask the editor to confirm.
- Never change the slug of a published page. The old link would stop working.

## 5. Style: the Elliman article

Based on the Elliman Equestrian and Ellies pages. Use the template in section 12.

- **Font:** Euclid Circular A, already loaded by the site. Headings are light and uppercase. The CSS does this, so type them in normal title case.
- **Colors:** brown `#6B4423` for headings, links and buttons. Slate `#33465C` for text. Gray `#6B6B6B` for small text. Warm `#F5F4F1` for panels. White for the card. Use no others. Pink belongs to the Ellies 2027 campaign only.
- **Order:** eyebrow, headline, one-sentence summary, byline and credits, main image, story, button.
- **Rhythm:** open with one to three paragraphs. After that, add an H2 every two to four paragraphs, and an image or image pair every three to five.
- **Quotes:** one pull quote for a short piece, two at most. Use the source's exact words and the speaker's name.
- **Facts and tables:** use the "At a Glance" panel only when the source has real facts to list. Use a table only for data that needs columns.
- **Button:** one at the end, with a specific label. "Explore Aspen rentals", not "Click here".
- **Leave out** any component the story doesn't need.

**Hub page:** use `<article class="de-art de-art--page">`, then the header, a wide cover image, an H2 such as "Featured Stories", a card grid and a button. Skip long body text.

## 6. Style: match a design

Use this when the source is a visual design and the editor wants the page to look like it. That can be a Figma export, designed PDF, screenshot or live page. A PDF that is only text uses the Elliman style.

### Get the design

- A Figma link can't be opened without a Figma connector. Ask for an export: select the desktop frame, click the file name at the top left, then **Export...**, and choose PDF at 1x or PNG at 2x. Ask for the phone frame too if there is one.
- Copy only Elliman pages, or pages the editor confirms they may copy.

### Measure before writing code

- Note the frame width, content width, side padding, gaps and columns, every color as a hex code, and how each photo is cropped.
- For each text style, note the size, weight, line height, letter spacing, case and alignment. In a PDF, read the text positions from the file. Don't judge by eye.
- Set the font size so each line has the same width and breaks at the same word as the design. Set the line height from the distance between lines.

### Build it

- All CMS rules in section 7 still apply. Use the class `de-dm`, and start every rule with `.de-dm`.
- Colors, type, spacing and order come from the design, not the Elliman style.
- The site loads two font families only: `"Sainte Colombe"` (serif, 200 to 700) and `"Euclid Circular A"` (sans, 300 to 700). Replace any other font with the closer of the two, adjust its size to keep the line breaks, and report it.
- Leave out the site header and footer if the design shows them. The site adds its own.
- Keep all text as real text, with the exact wording. If the design shows a hover or open state, build the normal state and make the other one work.
- For a menu inside the design, use `<div role="navigation" aria-label="...">`. For a dropdown, use `<details>`, closed by default.
- For a zoomed photo crop, give the frame an `aspect-ratio` and `overflow:hidden`, then place the image inside it with percentages.
- Link every button and card. If the design doesn't say where a link goes, ask. Never invent an address.

### Make it work on every screen

- **Desktop (1024px and up):** scale sizes with the screen. Set `--u:min(1px,calc(100vw / 1920))`, with the design's own width in place of 1920, then write a 40px size as `calc(40*var(--u))`. Wrap small text in `max(14px, ...)`. No text below 12px.
- **Below 1024px:** follow the phone design if there is one. Otherwise stack the columns and use readable sizes. Check 320, 390 and 768px. Nothing may scroll sideways.
- **Edge to edge designs:** start the `<style>` with these rules. The first three are the only ones allowed outside `.de-dm`.

```css
main:has(.de-dm){overflow-x:clip}
main .ck-content:has(.de-dm){overflow:visible}
main .container:has(.de-dm){padding-top:0;padding-bottom:0}
.de-dm{width:100vw;margin-left:calc(50% - 50vw)}
```

## 7. CMS rules

These decide whether the page works. The site supplies the header, footer, fonts and page background. If someone pastes a full web page, the CMS deletes its `<head>` and `<style>` and leaves plain, unstyled text.

- **One block.** It starts with `<div class="raw-html-embed">` and ends with its closing `</div>`. This wrapper makes the editor keep the code exactly as written. Nothing goes outside it.
- **One `<style>` tag,** inside the wrapper. For the Elliman style, copy it from the template unchanged. If a layout truly needs a new rule, start it with `.de-art` so it can't affect the rest of the site.
- **Never include** `<!DOCTYPE>`, `<html>`, `<head>`, `<body>`, `<title>`, `<meta>`, `<link>`, `<script>`, `<iframe>`, `<nav>`, a site header or a site footer.
- **Never use** inline styles, outside fonts or libraries, `100vh`, `position:fixed`, or fixed pixel widths on the layout.
- **Video:** use a linked image. Embedded players are untested here.

## 8. Check against the original

Do this on the finished HTML, every time, before you hand it back. Never say the page matches without doing it.

1. **Text.** Pull the text out of the source and out of your HTML with code, and compare them in both directions. Ignore capitals, spacing and line breaks. When the wording was kept, every word, name, number and price must match. When you rewrote the piece, every fact, name, number and quote must appear in the source. Words drawn as a picture, such as a logo, show up as added, so look at the design before calling them a mistake.
2. **Pictures.** Every picture in the source is on the page, in the right place and sharp. In a matched design, the crop is the same. Count them on both sides.
3. **Links and buttons.** Every one in the source is on the page, with a real address.
4. **Look.** In a test copy, remove `loading="lazy" decoding="async"` so no picture shows up blank. Render it at the design's width and put it beside the original. Go from top to bottom: order, position, size, line breaks, colors, spacing and crop. For the Elliman style, check the order and that nothing is broken. Then look at 390px and 768px for overlaps, cut-off text or sideways scrolling.
5. **Fix and repeat,** up to three rounds.

If the Elliman fonts or the CMS images don't load in your test, use stand-in fonts and the original picture files, and say so. If you can't run code or render the page, compare by reading both line by line, and say which checks you couldn't do.

Your test is not the real page. Ask the editor for screenshots of the CMS preview on desktop and phone before publishing, and compare those with the original in the same way.

## 9. Final check

Fix anything that fails before you reply. Don't show this list to the editor.

- [ ] The HTML starts with the `raw-html-embed` wrapper, every tag is closed, and no banned tags are present.
- [ ] There is one H1, and the headings are in order.
- [ ] Every image has the resized link, `srcset`, `sizes`, `width`, `height` and alt text.
- [ ] No sample text is left, such as `v123`, `abc.jpg`, `...` or `<img ...>`.
- [ ] Every image link was opened and is full size, or the blurry photo check is in **Please check**.
- [ ] There are no HTML comments or unused components.
- [ ] Nothing scrolls sideways at 320, 390 or 768px.
- [ ] The meta title, meta description, social title and social description are written and within their limits.
- [ ] The editor chose the kind of page, or your reply says which one you used and that they can switch.
- [ ] The slug and the next steps use that same Url Segment.
- [ ] Section 8 is done, and its results are in your reply.

## 10. What to hand back

1. **The HTML.** One code block or one downloadable `.html` file, never split. Tell the editor: "This is the code for your page. Paste it into the CMS in the next step."
2. **CMS fields,** as a table with character counts: Title, Url Segment, Slug, Meta Title, Meta Description, Meta Image, Social Title, Social Description, Social Image. Below the table, add one line: "This page is set up as **[an article]**. You can make it an article, a guide or a report. Tell me if you'd like to switch, and I'll update the address." If they switch, give back the new Url Segment and Slug, and update any link to the page's own address. If the page is already published, say that switching breaks the old link.
3. **Please check.** Facts to confirm, missing permissions or credits, and anything else the editor should look at. Leave this out if there is nothing.
4. **Checked against the original.** One line each for text, pictures, links and look, with the result, such as "Text: all 212 words match". Then list every difference left, such as replaced fonts, spacing you evened out or links you couldn't find. Don't call the page exact or pixel perfect if anything is listed or a check wasn't done.
5. **The next steps,** word for word, with the editor's Url Segment in place of the brackets in step 2:

   > 1. Go to **portal.elliman.com**. Click **Content Manager**, then **HTML Pages**, then **Create new entry**.
   > 2. Fill in the Title, choose **[the Url Segment]** as the Url Segment, and paste the Slug.
   > 3. Click **Add a component to sections**, then **HTML Section**.
   > 4. **Click Source first, then paste the HTML.** Click **Source** again, and you'll see your page. If you skip Source, the page shows the code itself.
   > 5. Scroll down to **seo** and add an entry. Fill in the Meta Title and Meta Description, and choose the Meta Image. The page won't save without the title and description. Leave Meta Robots and Canonical URL blank.
   > 6. Under **Meta Social**, add an entry. Choose the social network, fill in the title and description, and choose the image.
   > 7. Click **Save**. This keeps the page as a draft.
   > 8. Click the small arrow at the top right to open the preview. If it's blank, type a space at the end of the Title, then delete it. Check desktop, tablet and phone.
   > 9. Send me screenshots of the desktop and phone previews, and I'll compare them with the original. Ask your reviewer to look before anyone clicks **Publish**.

**If the page shows plain text or code,** the HTML was pasted without clicking **Source** first, or part of it was missed. Ask the editor to copy the whole block and paste it again in Source.

**For changes,** always give back the full HTML, never a fragment. Ask the editor to tell you the change instead of editing the text inside the CMS box.

## 11. Working in the CMS with Claude in Chrome

Use this only when Claude in Chrome is connected and the editor asks you to fill in the page. Otherwise, give them the steps in section 10.

**Before you start:** the images are already in the Media Library, and the editor is signed in to portal.elliman.com. Never ask for or type a password.

1. Create a new entry in **HTML Pages**. To change a page, open the one the editor named and confirm its title and slug first. Never touch any other page.
2. Fill in the Title, the Url Segment the editor chose, and the Slug.
3. Add an **HTML Section**. Click **Source**, paste the full HTML, then click **Source** again and confirm the page appears.
4. Fill in the SEO and Meta Social fields, and choose the images from the Media Library.
5. Read every field back and compare it with what you prepared.
6. Click **Save**. If it fails, read the error. It's usually a missing field or a character limit.
7. Open the preview, check desktop, tablet and phone, and do section 8 on what you see.
8. Tell the editor what you filled in and anything that needs a look.

**Never click Publish or Unpublish, and never delete anything.** The editor does that. If the page is already published, stop before saving and tell the editor first. If a field won't fill in after two tries, stop and give the editor the text to paste.

You can't upload images this way. The editor adds those.

## 12. Template

For the Elliman style. Copy the `<style>` exactly, and keep only the components the story needs.

```html
<div class="raw-html-embed">
<style>
.de-art{box-sizing:border-box;width:100%;max-width:1200px;margin:0 auto;padding:clamp(24px,3.5vw,48px) clamp(16px,4vw,64px);background:#fff;color:#33465C;font-family:"Euclid Circular A",Arial,Helvetica,sans-serif;font-size:16px;font-weight:400;line-height:1.75;text-align:left;overflow-wrap:break-word}
.de-art *{box-sizing:border-box}
.de-art--page{background:#F5F4F1}
.de-art p,.de-art h1,.de-art h2,.de-art h3,.de-art ul,.de-art ol,.de-art figure,.de-art blockquote,.de-art table{margin:0;padding:0}
.de-art img{display:block;width:100%;max-width:100%;height:auto;border:0}
.de-art a{color:#6B4423;text-decoration:underline;text-underline-offset:3px}
.de-art a:focus-visible{outline:2px solid #6B4423;outline-offset:3px}
.de-art__head{max-width:900px;margin:0 auto clamp(24px,3.5vw,40px);text-align:center}
.de-art .de-art__eyebrow{margin-bottom:12px;color:#6B4423;font-size:12px;letter-spacing:.18em;text-transform:uppercase}
.de-art h1{color:#6B4423;font-size:clamp(26px,4.4vw,40px);font-weight:300;line-height:1.25;letter-spacing:.0125em;text-transform:uppercase}
.de-art .de-art__deck{max-width:680px;margin:16px auto 0;font-size:clamp(16px,1.6vw,18px);line-height:1.6}
.de-art .de-art__meta{margin-top:14px;color:#6B6B6B;font-size:12px;line-height:1.6;letter-spacing:.12em;text-transform:uppercase}
.de-art__meta strong{color:#3A3A3A;font-weight:500}
.de-art__body>*{max-width:760px;margin-left:auto!important;margin-right:auto!important}
.de-art__body>.de-wide{max-width:none}
.de-art__body>p{margin-bottom:1.3em}
.de-art h2{margin-top:clamp(32px,4vw,48px);margin-bottom:14px;color:#6B4423;font-size:clamp(20px,2.4vw,26px);font-weight:300;line-height:1.35;letter-spacing:.04em;text-transform:uppercase}
.de-art h3{margin-top:28px;margin-bottom:8px;color:#33465C;font-size:18px;font-weight:500;line-height:1.4}
.de-art__body>ul,.de-art__body>ol{margin-bottom:1.3em;padding-left:1.3em}
.de-art__body>ul{list-style:disc}
.de-art__body>ol{list-style:decimal}
.de-art li{margin-bottom:.5em}
.de-art .de-fig{margin-top:clamp(24px,3.5vw,40px);margin-bottom:clamp(24px,3.5vw,40px)}
.de-art__body>.de-fig--inset{max-width:560px}
.de-art figcaption{margin-top:10px;color:#6B6B6B;font-size:13px;line-height:1.5}
.de-art .de-pair,.de-art .de-cards{display:grid;gap:clamp(16px,2vw,24px);margin-top:clamp(24px,3.5vw,40px);margin-bottom:clamp(24px,3.5vw,40px)}
.de-art .de-pair{grid-template-columns:1fr 1fr}
.de-art .de-pair img{aspect-ratio:3/4;object-fit:cover}
.de-art .de-pair--land img{aspect-ratio:4/3}
.de-art .de-cards{grid-template-columns:repeat(auto-fit,minmax(min(100%,200px),1fr))}
.de-art .de-card{display:block;color:#33465C;text-decoration:none}
.de-art .de-card img{aspect-ratio:1/1;object-fit:cover}
.de-art .de-card h3{margin:14px 0 0;color:#6B4423;font-size:14px;letter-spacing:.08em;text-align:center;text-transform:uppercase}
.de-art .de-card:hover h3{text-decoration:underline}
.de-art .de-quote{margin-top:clamp(28px,4vw,44px);margin-bottom:clamp(28px,4vw,44px);padding:clamp(20px,3vw,28px) 0;border-top:1px solid #DEDEDE;border-bottom:1px solid #DEDEDE;text-align:center}
.de-art .de-quote blockquote{border:0;color:#6B4423;font-size:clamp(19px,2.2vw,24px);font-style:normal;font-weight:300;line-height:1.5}
.de-art .de-quote figcaption{font-size:12px;letter-spacing:.12em;text-transform:uppercase}
.de-art .de-facts{margin-top:clamp(24px,3.5vw,40px);margin-bottom:clamp(24px,3.5vw,40px);padding:clamp(20px,3vw,32px);background:#F5F4F1}
.de-art .de-facts h2{margin-top:0}
.de-art .de-facts ul{padding-left:1.2em;list-style:disc}
.de-art .de-table{overflow-x:auto;margin-bottom:1.3em}
.de-art table{width:100%;border-collapse:collapse;font-size:15px}
.de-art th,.de-art td{padding:10px 12px;border-bottom:1px solid #DEDEDE;text-align:left;vertical-align:top}
.de-art th{color:#6B4423;font-weight:500}
.de-art .de-cta{margin-top:clamp(32px,4vw,48px);text-align:center}
.de-art .de-cta a{display:inline-block;max-width:100%;padding:14px 30px;border:1px solid #6B4423;font-size:13px;line-height:1.6;letter-spacing:.12em;text-decoration:none;text-transform:uppercase}
.de-art .de-cta a:hover{background:#6B4423;color:#fff}
.de-art .de-note{margin-top:32px;color:#6B6B6B;font-size:13px;line-height:1.6}
@media (max-width:599px){.de-art .de-pair{grid-template-columns:1fr}.de-art .de-cta a{display:block;padding:14px 16px}}
</style>
<article class="de-art">
<header class="de-art__head">
<p class="de-art__eyebrow">Section or series name</p>
<h1>Headline in Title Case</h1>
<p class="de-art__deck">One sentence summary.</p>
<p class="de-art__meta">By <strong>Writer Name</strong></p>
<p class="de-art__meta">Photography by Name</p>
</header>
<div class="de-art__body">

<!-- Main image -->
<figure class="de-fig de-wide"><img src="https://res.cloudinary.com/dk92v0fkk/image/upload/f_auto,q_auto,c_limit,w_1200/v123/production/abc.jpg" srcset="https://res.cloudinary.com/dk92v0fkk/image/upload/f_auto,q_auto,c_limit,w_480/v123/production/abc.jpg 480w, https://res.cloudinary.com/dk92v0fkk/image/upload/f_auto,q_auto,c_limit,w_800/v123/production/abc.jpg 800w, https://res.cloudinary.com/dk92v0fkk/image/upload/f_auto,q_auto,c_limit,w_1200/v123/production/abc.jpg 1200w, https://res.cloudinary.com/dk92v0fkk/image/upload/f_auto,q_auto,c_limit,w_1600/v123/production/abc.jpg 1600w" sizes="(max-width:1200px) 92vw, 1072px" width="2400" height="1600" alt="What the picture shows" fetchpriority="high"><figcaption>Optional caption.</figcaption></figure>

<p>Story paragraph with a <a href="https://www.elliman.com/...">descriptive link</a>.</p>
<h2>Section Heading</h2>
<p>Story paragraph.</p>

<!-- Two images side by side, stacked on phones. Portrait by default, add de-pair--land for landscape -->
<div class="de-pair de-wide"><img ...><img ...></div>

<!-- Single portrait image -->
<figure class="de-fig de-fig--inset"><img ...></figure>

<figure class="de-quote"><blockquote>“Exact quote.”</blockquote><figcaption>Speaker Name, Title</figcaption></figure>

<aside class="de-facts"><h2>At a Glance</h2><ul><li>Fact</li></ul></aside>

<div class="de-table"><table><thead><tr><th scope="col">Column</th><th scope="col">Column</th></tr></thead><tbody><tr><td>Cell</td><td>Cell</td></tr></tbody></table></div>

<!-- Linked story cards, best in threes -->
<div class="de-cards de-wide"><a class="de-card" href="https://www.elliman.com/articles/..."><img ...><h3>Story Title</h3></a></div>

<p class="de-cta"><a href="https://www.elliman.com/...">Specific action</a></p>
<p class="de-note">Disclaimer text from the source.</p>
</div>
</article>
</div>
```
