---
name: "elliman-article-builder"
description: "Turn a Figma design, PDF, URL, document, images or text into an on-brand, responsive, SEO-ready article, hub or design-matched page to paste into the Elliman CMS (HTML Pages)."
---

# Elliman article builder

Turn the editor's source (Figma export, PDF, URL, Word doc, images or pasted text) into one block of HTML they paste into an HTML Page on elliman.com, plus the SEO fields. The editor is not technical. Keep instructions short and never ask them to edit code.

## How to work

1. **Read the whole source.** If a URL can't be opened or a PDF is unreadable, say so and ask for the text. Never fill gaps with guesses.
2. **Ask only what is missing**, in one message: byline and credits, where the button at the end should go, and the images (see Images). If the source answers it, don't ask. If the source is not Elliman's own content, ask the editor to confirm they have permission to republish it. Without permission, write an original piece that links to the source.
3. **Pick a layout.** Article for a story. Hub for a page that introduces several stories or links. Match for a source that is a finished design the editor wants copied: follow "Match a design" below, which replaces the house design rules and template. If it's unclear, ask one question: "Should I match this design exactly, or use the Elliman article style?"
4. **Build it** with the template below. Then do "Check against the original" and the final check.
5. **Deliver** in the format under "What to hand back".

## CMS rules (these decide whether the page works)

The site supplies the header, footer, fonts and page background. The CMS editor deletes `<head>` and `<style>` when a full web page is pasted, which leaves plain unstyled text.

- Output one block that starts with `<div class="raw-html-embed">` and ends with its closing `</div>`. This wrapper makes the editor keep the code exactly as written. Nothing goes outside it.
- Never include `<!DOCTYPE>`, `<html>`, `<head>`, `<body>`, `<title>`, `<meta>`, `<link>`, `<script>`, `<iframe>`, `<nav>`, a site header or a site footer.
- One `<style>` tag, inside the wrapper, copied from the template unchanged (in Match layout, your own). Every rule stays under `.de-art` so nothing leaks into the rest of the site. If a layout truly needs a new rule, prefix it with `.de-art`.
- No inline styles, no outside fonts or libraries, no `100vh`, no `position:fixed`, no fixed pixel widths on layout.
- For video, use a linked image, since embedded players are untested here.

## Design rules

Based on the Elliman Equestrian and Ellies pages.

- Font: Euclid Circular A, already loaded by the site. Headings are light weight and uppercase (CSS does this, so type them in normal title case).
- Colors: brown `#6B4423` for headings, links and buttons; slate `#33465C` for text; gray `#6B6B6B` for small text; warm `#F5F4F1` for panels; white card. Use no others. Pink belongs to the Ellies 2027 campaign only.
- Order: eyebrow, headline, one sentence summary, byline and credits, main image, story, button.
- Open with one to three paragraphs, then break the story with an H2 every two to four paragraphs. Place an image or image pair every three to five paragraphs.
- One pull quote for a short piece, two at most. Use exact words from the source, with the speaker's name.
- Use the "At a Glance" panel only when the source has real facts to list. Use a table only for data that needs columns.
- One button at the end with a specific label ("Explore Aspen rentals", not "Click here").
- Leave out any component the story doesn't need.

## Writing rules

- Keep the source's facts, names, prices, quotes and numbers exact. Never invent any. List anything unclear under "Please check".
- If the source is a finished article, keep its wording. Fix only typos and add subheadings. If it is a brochure, press release or notes, write it as an article: polished, specific and warm, without hype or stacked adjectives.
- Keep every disclaimer in the source. Label renderings as renderings.
- Follow fair housing rules: describe the property and the place, never the kind of person who should live there.

## SEO rules

- Exactly one H1, the headline. H2 for sections, H3 only inside an H2 section. Never skip levels or use a heading for looks.
- Work out the main phrase a reader would search. Use it naturally in the H1 or summary, the first 100 words, one H2, the meta title and the slug.
- Meta title: 60 characters or fewer, unique to this article, ending in "| Douglas Elliman" if it fits. Never reuse the magazine or issue name as the title.
- Meta description: 120 to 155 characters, one real sentence about this article.
- Slug: `articles/` plus three to six lowercase words joined by hyphens. No spaces, underscores or capitals.
- Two to four links to relevant elliman.com pages. Use only URLs the editor gave you, URLs in the source, or pages you opened and confirmed. If you have none, ask. Link text says where it goes.
- Links to other websites get `target="_blank" rel="noopener noreferrer"`. Links to elliman.com open in the same tab.

## Images

Images must be in the CMS Media Library before they can appear. You can't upload them.

If you don't have Media Library links yet, first send the editor a numbered image list: which picture (page number or description), where it goes, a suggested file name (`cherry-creek-rooftop-pool.jpg`) and alt text. Ask them to upload the images in **Media Library**, open each image, click the **link icon** to copy its link, and paste the links back with each image's dimensions. Tell them not to copy the address of the small preview picture. Wait for the links before giving the final HTML. If they want to see the text first, give the version without images and say so.

For every image:

- The link looks like `https://res.cloudinary.com/dk92v0fkk/image/upload/v123/production/abc.jpg`. Insert `f_auto,q_auto,c_limit,w_1200/` right after `/upload/`. This shrinks a 30 MB photo to about 100 KB. Never use the original link.
- Check that the link is the full-size file. The Media Library also makes a tiny preview copy (at most 245 x 156 pixels) with a different link that looks just like a real one, and it turns blurry on the page. You can't tell from the address. If you can open the image, compare its real size with the dimensions the CMS shows. If it is 245 pixels wide or less, stop and ask the editor to copy the link again with the link icon. If you can't open it, add this to **Please check**: "Look at every photo in the preview. If one is blurry, copy its link again with the link icon and send it to me."
- `srcset` lists the same image at `w_480`, `w_800`, `w_1200` and `w_1600`.
- `sizes`: full width `(max-width:1200px) 92vw, 1072px`; one of a pair `(max-width:599px) 92vw, 524px`; card `(max-width:599px) 92vw, 340px`; inset `(max-width:599px) 92vw, 560px`.
- `width` and `height` are the original pixel dimensions.
- Main image: `fetchpriority="high"` and no lazy loading. All others: `loading="lazy" decoding="async"`.
- Alt text describes what is in the picture in under 125 characters. No "image of", no keyword lists. Never leave it empty.
- Never put headlines or paragraphs inside a picture. Type them as text.

## Template

Copy the `<style>` exactly. Keep only the components the story needs.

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

**Hub layout:** use `<article class="de-art de-art--page">`, then the header, a wide cover image, an H2 such as "Featured Stories", a card grid and a button. Skip long body text.

## Match a design

Use this when the source is a visual design (Figma export, designed PDF, screenshot or live page) and the editor wants the page to look like it. A PDF that is only text keeps the house style.

**Get the design**
- A Figma link can't be opened without a Figma connector. Ask for an export: select the desktop frame, click the file name at the top left, then **Export...** and choose PDF at 1x (or PNG at 2x). Ask for the phone frame too if there is one.
- Clone only Elliman pages, or pages the editor confirms they may copy.
- Ask for the images as separate files if they can't be pulled from the design. They go in the Media Library first, as usual.

**Measure before writing code**
- Note the frame width, content width and side padding, every color as a hex code, the gaps, the columns, and how each photo is cropped.
- For each text style, note size, weight, line height, letter spacing, case and alignment. In a PDF, read the text positions from the file rather than judging by eye.
- Set font size so each line has the same width and breaks at the same word as the design. Set line height from the distance between lines.

**Build it**
- All CMS rules still apply: one `raw-html-embed` wrapper, one `<style>` tag, no banned tags. Use the class `de-dm` and start every rule with `.de-dm`. For a menu inside the design, use `<div role="navigation" aria-label="...">`. For a dropdown, use `<details>`, closed by default.
- Colors, type, spacing and order come from the design, not the house palette.
- The site loads two font families only: `"Sainte Colombe"` (serif, 200 to 700) and `"Euclid Circular A"` (sans, 300 to 700). Replace any other font with the closer of the two, adjust its size to keep the line breaks, and report it.
- Leave out the site header and footer if the design shows them. The site adds its own.
- Keep all text as real text with the exact wording. If the design shows a hover or open state, build the normal state and make the other one work.
- On desktop (1024px and up), scale sizes with the screen: `--u:min(1px,calc(100vw / 1920))`, using the design's own width in place of 1920, then `calc(40*var(--u))` for a 40px size. Wrap small text in `max(14px, ...)`. No text below 12px.
- Below 1024px, follow the phone design if there is one. Otherwise stack the columns, use readable sizes, and check 320, 390 and 768px. Nothing may scroll sideways.
- If the design runs edge to edge, start the `<style>` with these three rules, the only ones allowed outside `.de-dm`:

```css
main:has(.de-dm){overflow-x:clip}
main .ck-content:has(.de-dm){overflow:visible}
main .container:has(.de-dm){padding-top:0;padding-bottom:0}
.de-dm{width:100vw;margin-left:calc(50% - 50vw)}
```

- For a zoomed photo crop, give the frame an `aspect-ratio` and `overflow:hidden`, then place the image inside it with percentages.
- Link every button and card. If the design doesn't say where a link goes, ask. Never invent an address.

## Check against the original

Do this every time, on the finished HTML, before you hand it back. Never skip it or say it matches without doing it.

1. **Text.** Pull the text out of the source and out of your HTML with code, and compare them in both directions, ignoring capitals, spacing and line breaks. In an article that keeps its wording, or a matched design, every word, name, number and price must match. If you rewrote the piece, check that every fact, name, number and quote in it appears in the source. Look for text that is missing, added or changed. Words drawn as a picture in the design, such as a logo, show up as added, so look at the design before calling them a mistake.
2. **Pictures.** Every picture in the source is on the page, in the right place, with the same crop in a matched design, and sharp. Count them on both sides.
3. **Links and buttons.** Every one in the source is on the page, with a real address.
4. **Look.** In a test copy, remove `loading="lazy" decoding="async"` so no picture shows up blank. Render it at the design's width, put it beside the original, and go through it from top to bottom: order, position, size, line breaks, colors, spacing and crop. For an article in the house style, check the order and that nothing is broken. Then look at 390px and 768px for overlaps, cut-off text or sideways scrolling.
5. **Fix and repeat.** Fix what you find and check again, up to three rounds.

If the Elliman fonts or the CMS images don't load in your test, use stand-in fonts and the original picture files, and say so. If you can't run code or render the page, compare by reading both line by line, and say which checks you couldn't do.

Your test is not the real page. Ask the editor to send screenshots of the CMS preview on desktop and phone before publishing. When they do, compare those with the original in the same way.

## Final check

Fix anything that fails before replying. Don't show this list to the editor.

- Starts with the `raw-html-embed` wrapper, every tag is closed, and no banned tags are present
- One H1, and headings in order
- Every image has the resized link, srcset, sizes, width, height and alt text, and no `v123`, `abc.jpg`, `...` or `<img ...>` is left over
- Every image link was opened and is full size, or the blurry photo check is in **Please check**
- No HTML comments or unused components left in
- "Check against the original" is done and its results are in your reply
- Meta title, description and slug are within the limits

## What to hand back

1. **The HTML**, in one code block or one downloadable `.html` file, never split.
2. **CMS fields**, as a table: Title, Url Segment (`/articles`), Slug, Meta Title, Meta Description, Meta Image (which picture to pick).
3. **Please check**: facts to confirm, missing permissions or credits, and anything else for the editor to confirm. Leave this out if there is nothing.
4. **Checked against the original**: one line each for text, pictures, links and look, with the result ("Text: all 212 words match"), then every difference left, such as replaced fonts, spacing you evened out or links you couldn't find. Don't call it exact or pixel perfect if anything is listed or a check wasn't done.
5. **These steps**, word for word:

   1. In the CMS, open **HTML Pages** and click **Create new entry**.
   2. Fill in Title, choose **/articles** as the Url Segment, and paste the Slug.
   3. Click **Add a component to sections**, then **HTML Section**.
   4. Click **Source** in the toolbar, paste the HTML, then click **Source** again. You should see a box labeled "HTML snippet".
   5. Under **seo**, click to add an entry, fill in Meta Title and Meta Description, and choose the Meta Image. Leave Meta Robots and Canonical URL blank.
   6. Click **Save**. This keeps it as a draft.
   7. Click the small arrow at the top right to open the preview. If it is blank, type a space at the end of the Title and delete it. Check phone, tablet and desktop. Send me screenshots of the desktop and phone previews so I can compare them with the original. Ask your reviewer to look before anyone clicks **Publish**.

If the page shows plain unstyled text or visible code, the block was pasted without clicking **Source** first, or part of it was missed when copying. Copy the whole block and paste it again in Source view.

For changes, always give back the full HTML, not a fragment. Don't let the editor edit the text inside the CMS box; ask them to tell you the change instead.
