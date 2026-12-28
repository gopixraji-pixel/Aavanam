# From Paperdesk to Aavanam

[Project overview](../README.md) · [தமிழில் வழிகாட்டி](tamil.md)

## Two photos, one printout

A customer has a photo of the front of a card and another of the back. Both are tilted. The customer wants the two sides together on one sheet, at the right size.

That small job shaped Aavanam. Cropping alone leaves several decisions to the operator. Where does the card end? Is the dark strip a shadow or part of the border? Will the printer shrink the layout?

The project began as **Paperdesk**, a collection of offline PDF tools. Work at a Tamil Nadu service centre gave it a more specific direction. The operator needed a way to correct the automatic crop, check the layout and print without sending a customer's document to a website. Its new name, **Aavanam** (ஆவணம்), means *document* in Tamil.

The ID workflow now starts with automatic edge detection. The operator can move any of four corners before straightening the image. The layout uses a card size of **85.60 × 53.98 mm**. Printing at **Actual size** or **100%** avoids an extra scaling step in the print dialog.

## Reading the useful part of a page

A sheet of stamp paper can contain an ornate heading, a serial number, handwriting, a seal and a few lines of typed Tamil. Reading every mark can make it harder to find the paragraph that matters.

Aavanam offers two ways to approach that page.

- **Reader** checks each PDF page for embedded text. It can copy text that is already there and recognise a scanned page in the same file.
- **Read text** lets the operator mark a smaller area. An **Ignore** region can exclude a seal or border. The operator can then select, review and copy the words.

The distinction matters for Tamil documents. A single misplaced vowel sign can change a word. A dropped zero or a mistaken letter can change a survey reference. The original image remains the reference when reviewing a reading.

## From a scan to a draft

**Nilam drafts** brings the reviewed text into a drafting workflow. Its 20 formats include rental agreements, agreements for sale and consent to offer collateral. For example, an operator preparing a rental agreement can review the monthly rent and deposit separately before using the draft.

The person preparing the document must verify names, dates, amounts, property details and legal wording. Document-type warnings in the PDF editor cannot establish authenticity or verify a digital signature.

## What build 246 showed

The beta checks used generated samples. Android and Windows app handoffs were simulated in browser tests.

| Check | Observation |
| --- | --- |
| Mixed PDF | A two-page sample used embedded text on page one and started OCR on the scanned second page. |
| Tamil and English OCR | The recogniser preserved `047`, `32/4B`, `200.50` and `0081` on a seven-line sample. It read **வாடகை** as **வாடைகை**. |
| Fine print | A second English pass clipped the start of one line. The original reading remained available. |
| ID layout | Both card rectangles in the exported PDF were within 0.02 mm of the target dimensions. A physical print still needs a ruler check. |
| Editing | A Tamil and English line was changed, undone, redone, saved and read back. Reordered pages, grayscale copies and two-up sheets also reopened. |

These examples show specific successes and errors. They cannot establish an overall OCR accuracy rate.

## Keeping the Android download smaller

Build 246 removed the optional single-word comparison feature. The direct APK went from **55.50 MB** in build 245 to **36.95 MB**, a reduction of about **33.4%**.

The retained Android OCR assets matched the previous build byte for byte. The main reader uses a PP-OCRv6 Tiny text detector and a Tamil PP-OCRv5 Mobile recogniser. Tesseract remains available for a second look at English fine print. Download size and working memory need separate measurements.

## What the next test should measure

1. Open the same large synthetic scan several times on a low-memory Android phone. Record startup time, peak memory and memory after closing the page.
2. Upgrade from the previous preview on a test device. Check preferences, saved drafts and the Android share sheet in airplane mode.
3. Print a sample card at 100% and measure both edges with a ruler.
4. Open a converted DOCX in Microsoft Word and check Tamil shaping, spacing and page breaks. Check installed Windows OCR languages separately.

[Back to Aavanam](../README.md)
