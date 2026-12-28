# Aavanam (ஆவணம்)

**Offline document tools for Tamil and English** · Created by **Gopi Annamalai**

ஆவணம் மூலம் இணைய இணைப்பின்றித் தமிழ், ஆங்கில ஆவணங்களைப் படிக்கலாம், திருத்தலாம், அச்சுக்குத் தயாரிக்கலாம்.

[தமிழில் வழிகாட்டி](docs/tamil.md) · [The story behind Aavanam](docs/project-story.md) · [What we tested](#beta-checks)

Aavanam grew out of everyday work at a Common Service Centre and print shop in Tamil Nadu. A customer might bring two photos of an ID, a scanned agreement with a stamp across the page, or a PDF that is too large for an application form. Aavanam brings those jobs together on the device.

**Build 246 · Closed beta candidate**  
This repository contains project documentation. Source code and installation files are not published here. No open-source licence has been selected.

## Pick a task

| What you need | Where to start |
| --- | --- |
| Copy a paragraph from a scanned image | Open **Read text**, mark the paragraph with **Area**, cover unwanted marks with **Ignore**, then choose **Read selection**. |
| Read a mixed PDF | **Reader** uses embedded text where available and runs Tamil and English OCR on scanned pages. Select a line to copy it. |
| Correct a PDF | In **Edit PDF**, replace a supported line, add text or images, draw or highlight. Save a copy and reopen it to check the result. |
| Prepare pages for print | **Edit PDF → Page tools** groups page ordering, rotation, deletion, paper size, two pages per sheet and grayscale. |
| Fit a form's upload limit | Compress a PDF to a target size or resize an image. Check the file size and small print before submitting. |
| Print IDs and photos | Adjust the four crop corners, pair the front and back of a card, or lay out passport photos on A4. |
| Prepare a Tamil draft | Choose one of 20 **Nilam drafts** templates, such as a rental agreement. Review each field before using the draft. |

Other tools merge, split, crop and convert PDFs. **Reader** also opens images and DOCX files and lets you edit plain text and Markdown. DOCX opens in reading mode. PDF text edits work one line at a time and keep surrounding paragraphs in place.

## Platforms

| Edition | Requirements for build 246 |
| --- | --- |
| Android | Android 8.0 or later on 32-bit or 64-bit ARM devices |
| Windows | Windows x64 with WebView2 and .NET Framework 4.8. The preview executable is unsigned. |
| Standalone HTML | A recent version of Chrome or Edge. Open the single HTML file locally. |

## Privacy

Core document processing runs locally. The Android preview requests no permissions. It works without internet or camera access. If you choose to share a file or a crop with another app, that app handles the shared content under its own privacy settings.

## Beta checks

Automated tests used generated documents in offline Chromium. They covered Tamil and English text extraction, PDF editing and export, DOCX preview, image resizing, print layouts and all 20 draft templates. Android package checks also passed for both ARM architectures.

Physical Android upgrades, repeated scans on low-memory phones, native Windows behaviour and physical print measurements still need testing. [Read the results and known limitations](docs/project-story.md#what-build-246-showed).

**Reporting a problem**  
Include the build number, device, operating system, steps, expected result and what happened. Reproduce the issue with made-up data. Never post customer files, identity numbers, signatures, credentials or signing material in this public repository.
