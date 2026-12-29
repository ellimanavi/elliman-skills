# Elliman Page Builder

Turn a design into a finished page on elliman.com, using AI. No coding experience needed.

Give Claude a design, PDF, link or idea. It builds the page, and you paste it into the CMS.

## Watch the training

Seven minutes, from installing the skill to publishing your page.

https://github.com/user-attachments/assets/ce71ad7c-b9b9-423a-9abf-9dcab18b1396

**Prefer to read?** Open the [step-by-step PDF guide](https://github.com/ellimanavi/elliman-skills/blob/main/training/elliman-page-builder-guide.pdf). You can also [download the video in full quality](https://github.com/ellimanavi/elliman-skills/raw/main/training/elliman-page-builder-video.mp4).

## What you get

- **A page that matches your design,** as HTML ready to paste into the CMS
- **A layout for every screen:** phone, tablet and desktop
- **Fast, sharp images,** sized for each screen, with alt text
- **SEO and social text,** within the CMS character limits
- **Clear structure** for Google and AI answers
- **A final check** of the page against your original

## Install it once

The page builder is a Claude skill: a set of instructions in plain English, like one long prompt. Once it's installed, it's there whenever you need it.

1. In Claude, open **Plugins**. Some versions call it **Customize**; open that, then **Plugins**.
2. Click **Add**, then **Add marketplace**, then **Add from a repository**.
3. Paste this link and click **Add**:

   ```
   https://github.com/ellimanavi/elliman-skills
   ```

4. Open **Discover**, find **elliman-article-builder** and click **Add**.

**Can't add it?** Open Claude's **Settings**, then **Capabilities**, and turn on **Code execution and file creation**. On a company plan, an admin may need to allow it.

## Build a page

1. **Upload your images** to the CMS Media Library. Copy each image's link and file name, in page order.
2. **Start a new chat in Claude.** Type **/** and choose **elliman-article-builder**. Do this every time.
3. **Attach your design** and paste your image links. Add any instructions you want Claude to follow.
4. **Copy the HTML** Claude gives you.
5. **In the CMS, click Source first,** then paste. Click **Source** again to see your page.
6. **Add the meta title and meta description.** Both are required, or the page won't save.
7. **Preview** on desktop, tablet and phone, then click **Publish**.

## Tips

- **Use high-resolution images.** If you don't have the originals, Claude can cut them out of your design, but they may be less sharp.
- **Let Claude fill in the CMS.** With Claude in Chrome, it can paste the page, add the SEO text and save a draft. You still upload the images and click **Publish**.
- **Want a change?** Tell Claude in the same chat, then paste the new HTML over the old.
