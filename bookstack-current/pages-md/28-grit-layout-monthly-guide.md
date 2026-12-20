# GRIT Layout Monthly Guide

*Use this page each month when preparing the GRIT issue layout.*

**Start with the editorial package.** The [GRIT Monthly Editor Procedure](https://wiki.sandiahomeowners.org/books/shha-it-help-guide/page/grit-monthly-editor-procedure) explains how to prepare the text, ads, and images for layout. Use the steps below when you are doing the InDesign layout yourself.

---

<a id="bkmrk--1"></a>## Monthly Steps

**Starting fresh?** Save a new InDesign document in the month folder and follow [Install and run GRIT Import Text](#bkmrk-grit-import-text) below.

**Using a template?** Prepare your copy first.

- Copy the template into the month folder.
- Rename the file for the current month.
 
## Install and run GRIT Import Text in InDesign

Use **GRIT Import Text** to bring articles, tables and captions into your issue. Place ads and photos by hand. If you already see the script under **Window → Utilities → Scripts → User**, skip to [Import the issue](#bkmrk-grit-run-text).

### Install the script once

1. Download `GRIT Import Text.idjs` from the editor’s shared issue folder. If you received a ZIP file, unzip it first.
2. In InDesign, choose **Window → Utilities → Scripts**.
3. Right-click the **User** folder in the Scripts panel. Choose **Reveal in Explorer** on Windows or **Reveal in Finder** on Mac.
4. Open **Scripts Panel** if you see that folder. Copy `GRIT Import Text.idjs` there. Leave the newsletter’s `.md` file in your issue folder.
5. Return to InDesign and expand **User**. You should see **GRIT Import Text**.

### Import the issue

1. Open your issue document. If you’re starting fresh, choose **Window → Styles → Paragraph Styles**. In the panel menu, choose **Load All Text Styles**. Select the editor’s styles file (for example, `GRIT-2027-renamed_styles.indd`), select the GRIT paragraph and character styles, and click **OK**. This brings in the styles without copying any pages.
2. In your issue, select a **blank page** and a visible, unlocked layer.
3. In **Window → Utilities → Scripts**, expand **User** and double-click **GRIT Import Text**.
4. Choose the issue’s Markdown file (for example, `GRIT-2027-01.md`). The formatted articles appear in one new text frame.

**See a red plus on the frame?** More text is waiting. Click the red plus, then draw the next text frame where you want the story to continue. Repeat as needed. Running the script again would duplicate the articles.

---

<a id="bkmrk--3"></a>## Monthly Settings

### Change monthly accent color

- In InDesign: **Window → Color → Swatches**
- Select **Issue Accent Color**.
- Enter RGB value, or use the eyedropper tool.
 
---

<a id="bkmrk--5"></a>## Folder Structure

Your local folder structure should look like this:

 ```
month_name
  - Ads
  - Images
```

---

<a id="bkmrk--7"></a>## Download Assets

### Ads

Download the prepared ads from the current issue's **Ads folder in Google Drive**. The editor collects the Office's OneDrive ads and copies them into this layout package.

### Images

Download the matching **Images folder from the Google Drive issue package**. The editor gathers the actual files from the submissions app and email; filenames must match the text references.

---

<a id="bkmrk--9"></a>## Skeleton and Layout Setup

### Ensure all guides are visible

- **View → Grids &amp; Guides → Show Guides**
- **View → Screen Mode → Normal**
 
### Insert pages

Insert enough pages so the issue ends on a multiple of 4.

### Insert ads and images

- Use ads in planned ad frames.
- Use <kbd>Cmd+Shift+Click</kbd> to turn a master frame into an editable box.
- Use <kbd>Cmd+D</kbd> to place the image.
 
### Image fitting behavior

The image masters are created with an Object Style that fits the image you place into the largest dimension.

---

<a id="bkmrk--11"></a>## Preserve the editable layout package

Upload the editable InDesign source and all linked assets back to the Google Drive issue folder, along with the PDFs. After final proof approval, supply the editor with the complete source package for [long-term archiving in OneDrive](/books/shha-it-help-guide/page/grit-monthly-editor-procedure#bkmrk-archive-full-package). Preserve the folder structure and filenames; a PDF alone does not contain the editable layout source.

## GRIT Layout FAQ

### Do I need to use exact folder names?

Yes. Keep the month folder with `Ads` and `Images` subfolders so links and placement are predictable.

### Why does Cmd+Shift+Click matter?

It unlocks master-page frames so you can edit a specific issue page without changing the master itself.

### What if page count is not a multiple of 4?

Insert pages until the total is divisible by 4. Print layout and booklet flow depend on this.

### Related Pages

- [GRIT Contributor Guide](/books/shha-it-help-guide/page/grit-contributor-guide)
- [GRIT Internal Production Reference](/books/shha-it-help-guide/page/grit-internal-production-reference)
- [Quick Reference](/books/shha-it-help-guide/page/quick-reference)
