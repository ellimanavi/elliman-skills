

https://github.com/user-attachments/assets/ce71ad7c-b9b9-423a-9abf-9dcab18b1396



# Elliman skills for Claude

Skills that help Douglas Elliman editors publish on elliman.com with Claude.

A skill is a set of instructions in plain English, like one long prompt. You install it once, and Claude follows it whenever you choose it.

## Watch and read

- [Training video](https://github.com/ellimanavi/elliman-skills/raw/main/training/elliman-page-builder-video.mp4) (7 minutes; downloads to your computer)
- [Step-by-step PDF guide](https://github.com/ellimanavi/elliman-skills/blob/main/training/elliman-page-builder-guide.pdf)

## Elliman article builder

Turns a design, PDF, link or idea into a finished page for elliman.com. You get:

- **The page's HTML,** ready to paste into the CMS
- **SEO and social text,** within the CMS character limits
- **Fast, sharp images,** resized for phone, tablet and desktop, with alt text
- **Structure for search and AI answers**
- **A report** on how the page compares with your original

### Install (just once)

1. In Claude, open **Plugins**. Some versions call it **Customize**; open that, then **Plugins**.
2. Click **Add**, then **Add marketplace**, then **Add from a repository**.
3. Paste this link and click **Add**:

   ```
   https://github.com/ellimanavi/elliman-skills
   ```

4. Open **Discover**, find **elliman-article-builder** and click **Add**.

If you can't add it, open Claude's **Settings**, then **Capabilities**, and turn on **Code execution and file creation**. On a company plan, an admin may need to allow it.

### Use it (every time)

1. Start a new chat, type **/** and choose **elliman-article-builder**.
2. Attach your design, and add any instructions you want Claude to follow.
3. Paste your image links, with each file name, in page order.
4. Copy the HTML that Claude gives you. In the CMS, click **Source** first, then paste.

### Good to know

- Upload your images to the CMS Media Library first. High-resolution originals look best. If you don't have them, ask Claude to take them out of your design.
- With **Claude in Chrome**, Claude can fill in the CMS page for you and save it as a draft. You still upload the images and click **Publish**.
- Check every page on desktop, tablet and phone before it goes live.
