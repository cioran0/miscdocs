Okay, let's set up the page numbering in Microsoft Word LTSC 2024 so your front matter and preface use Roman numerals, and your main content (starting from Chapter 1) begins with Arabic numeral 1.

This involves using **Section Breaks** and configuring the **Page Numbering** for each section.

**Important Note:** While this is the standard way to handle this in Word, getting Section Breaks *perfect* for KDP conversion (especially if uploading a DOCX for print) requires careful checking of the KDP Print preview PDF. Sometimes unexpected formatting can occur at section breaks.

**Here's the process:**

**Step 1: Prepare Your Document Structure**

*   Ensure your document is logically structured with your front matter, preface, and Chapter 1 in the correct order.
*   Make sure Chapter 1 is set up to start on a new page (using a regular page break for now is fine, we'll replace it with a section break).

**Step 2: Insert the Section Break Before Chapter 1**

This is the critical step that tells Word to treat the content before and after this break as distinct sections with potentially different formatting (including page numbering).

1.  Place your cursor immediately *before* the Heading 1 for your "Chapter 1" title.
2.  Go to the **Layout** tab in the ribbon.
3.  In the "Page Setup" group, click on **Breaks**.
4.  Under "Section Breaks," select **Odd Page**.
    *   Choosing "Odd Page" ensures that Chapter 1 will always start on a right-hand page in a physical book, which is the standard convention. Word will automatically insert a blank page before Chapter 1 if necessary to make it start on an odd page.

**Step 3: Set Up Page Numbering for the Main Body Section (Starting at 1)**

Now that you have a section break, you can configure the page numbering for the content *after* the break.

1.  Place your cursor somewhere within the content of **Chapter 1** or any page *after* the Section Break you just inserted. This ensures you are working within the "Main Body" section.
2.  Go to the **Insert** tab in the ribbon.
3.  In the "Header & Footer" group, click on **Page Number**.
4.  Hover over **Format Page Numbers...**.
5.  In the "Page Number Format" dialog box:
    *   Under "Number format:", select **1, 2, 3, ...** (Arabic numerals).
    *   Under "Page numbering:", select **Start at:**.
    *   Make sure the value in the box next to "Start at:" is set to **1**.
6.  Click **OK**.

**Step 4: Set Up Page Numbering for the Front Matter/Preface Section (Roman Numerals)**

Now, configure the section *before* the Section Break to use Roman numerals.

1.  Place your cursor somewhere within your **front matter** (e.g., on the Copyright page, TOC page, or Preface page) - any page *before* the Section Break you inserted before Chapter 1. This ensures you are working within the "Front Matter" section.
2.  Go to the **Insert** tab in the ribbon.
3.  In the "Header & Footer" group, click on **Page Number**.
4.  Hover over **Format Page Numbers...**.
5.  In the "Page Number Format" dialog box:
    *   Under "Number format:", select **i, ii, iii, ...** (Lowercase Roman numerals are standard). You could choose uppercase (I, II, III) if preferred, but lowercase is more common.
    *   Under "Page numbering:", select **Continue from previous section**.
        *   *Optional:* If you *don't* want to count the very first pages (Half Title, Title Page) in the Roman sequence and want the Roman numerals to *visibly start* from the Copyright or Dedication page with 'i', you could select "Start at:" here and set it to 'i'. However, the convention is often to *count* the initial pages in the Roman sequence even if the number isn't displayed immediately. "Continue from previous section" is usually correct if you aren't using separate sections for the very first few pages without numbers displayed.
6.  Click **OK**.

**Step 5: Insert Page Numbers (Header or Footer)**

Now that you've defined the *format* for each section, you need to tell Word *where* to place the numbers.

1.  Go to the **Insert** tab.
2.  Click on **Page Number**.
3.  Choose **Top of Page** (Header) or **Bottom of Page** (Footer). Bottom center or bottom outside corner are common choices for print books.
4.  Select a style from the gallery (e.g., "Plain Number 2" for bottom center, "Plain Number 3" for bottom outside right).

**Step 6: Address "Link to Previous" in Headers/Footers**

When you insert a Section Break, Word automatically links the header and footer of the new section to the previous one. You need to *break* this link so that changing the numbering format or removing the number display in one section doesn't affect the others.

1.  **Double-click** in the **footer** area of a page *within your Main Body section* (Chapter 1 or later). This opens the Header & Footer Tools tab.
2.  In the "Navigation" group of the Header & Footer Tools tab, make sure **Link to Previous** is **deselected** (toggle it off if it's highlighted). This disconnects the footer of the Main Body from the Front Matter section.
3.  Scroll up and **double-click** in the **footer** area of a page *within your Front Matter section* (e.g., the Copyright page).
4.  In the "Navigation" group, check **Link to Previous**. This time, it should be linked back to the *previous* section (which for the very first section usually isn't linked, which is fine).
5.  **Repeat this process for the Header**. Double-click in the header of the Main Body section, deselect "Link to Previous". Double-click in the header of the Front Matter section, ensure it's not linked to the Main Body.

**Step 7: Hide Page Numbers on Specific Pages (Optional but Standard)**

You typically don't display page numbers on the Half Title, Title Page, or chapter start pages.

1.  **Double-click** in the header or footer area of the page you want to hide the number on (e.g., your Half Title Page, Title Page, or the first page of Chapter 1).
2.  In the Header & Footer Tools tab, in the "Options" group, check the box for **Different First Page**.
    *   This allows you to have a different header/footer (including no page number) on the very first page of *each section*. Since you used an "Odd Page" section break before Chapter 1, the first page of that Main Body section is Chapter 1 itself.
3.  With "Different First Page" checked, the page number will disappear from that specific first page of the section.
4.  You'll need to double-click the header/footer on your Half Title or Title Page (if they are the truly the first pages) and check "Different First Page" there too.

**Step 8: Final Review in Print Preview / PDF**

Before uploading the DOCX to KDP Print, use Word's Print Preview (`File > Print`) or ideally, save as PDF (`File > Save As > Save as Type: PDF`) and check the page numbering VERY carefully in the PDF.

*   Does the front matter use Roman numerals?
*   Does Chapter 1 start with Arabic numeral 1?
*   Are page numbers hidden on the pages you want them hidden on (Half Title, Title, Chapter starts)?
*   Are the numbers positioned correctly (bottom center, bottom outside)?

Getting this exactly right in Word, especially with section breaks and headers/footers, is probably the most frustrating part of using Word for print layout. Take your time and double-check each step and the final output.