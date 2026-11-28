# ATLAS X+ — Link-to-Lesson & Performance Update

## What changed
- Paste a Ministry library/category page URL. ATLAS attempts to read the page, discover linked book/PDF resources, and presents a selectable list instead of treating the directory page as the book itself.
- Select a discovered resource to extract its text and automatically start the lesson analysis. Direct PDF fetch is attempted first; where browser CORS blocks access, a text-reader fallback is attempted. The fallback returns extracted text, not a PDF binary.
- Extracted text is passed into the existing lesson pipeline for AI-generated summaries, concept points, mind maps, and questions. Review the extracted text before starting analysis.
- If the page is JavaScript-rendered, requires login/session cookies, or blocks automated reading, ATLAS explains the limitation and offers manual PDF upload or direct PDF URL as a fallback.
- Scanned/image-only PDFs are no longer turned into generic placeholder lessons. They require a text PDF or pasted text/OCR.
- PDF.js is dynamically loaded once and reused. Page extraction yields periodically to keep the UI responsive and caps each extraction batch at 80 pages. PDF upload limit is 180 MB.
- AI lesson results are cached per extracted lesson so navigating backward/forward does not repeat the same AI request.
- Mobile glass blur and page transitions are tuned to reduce GPU load while preserving the Liquid Glass appearance.

## Important limitations
- GitHub Pages is static hosting. It cannot bypass Ministry login, anti-bot protection, CORS, or access restrictions. The Jina Reader fallback is an external third-party service; URLs and page contents sent through it are handled by that provider. Do not submit private documents.
- AI-generated notes are based on extracted text only. Check the text area and compare the summary with the original source. If the source is incomplete or image-only, the AI cannot reliably summarize missing content.
- Some official catalog pages load their book list dynamically. If automatic discovery finds no files, download the PDF from the official page and upload it through the PDF tab.
- Do not upload full copyrighted textbooks or redistribute their contents. Use the official source for reading and create personal study notes within applicable rights.

## Deploy
Upload the contents of this folder to the root of the GitHub Pages repository. Keep `index.html`, `app.js`, `style.css`, `curriculum-data.js`, and `curriculum.json` together, preserving the `data/` directory.


## v11 — Scanned PDF / Arabic OCR

- PDF text extraction remains the first choice.
- Pages with no usable text layer are rendered in the browser and read with Tesseract.js (`ara+eng`).
- The analyzer also accepts one JPG/PNG/WebP page image directly.
- OCR runs in the visitor's browser. The OCR engine and language data are fetched from the CDN; extracted text is only sent to the selected AI provider when the user starts AI analysis.
- To keep mobile devices responsive, PDF processing is limited to 20 pages per batch. Change the page range and run another batch for the next pages.
- Always review OCR output before AI analysis; scan quality, skew, handwriting, tables, and complex equations can reduce accuracy.
- This is a static GitHub Pages build; it does not provide server-side private storage or secure admin authentication.


## ATLAS X+ v12 — Direct PDF workflow

This build is configured for direct PDF URLs only (for example, official ministry Blob Storage PDF links). The analyzer hides manual file upload and book-search modes. When a direct PDF URL is submitted, the app downloads the PDF in-browser, extracts text where available, uses Arabic/English Tesseract OCR on scanned pages, processes the complete PDF when started from a direct URL, then segments extracted content and starts the existing lesson analysis pipeline for summaries, mind maps, key points, and questions.

### Important hosting limitation
GitHub Pages is static hosting. Browser downloads from another domain require that domain to allow cross-origin requests (CORS). The app does not bypass CORS and does not send the PDF to an untrusted public proxy. If the official Blob Storage endpoint blocks browser CORS, a small trusted serverless proxy with strict allowlisting for the official ministry PDF host is required. This cannot be securely solved by front-end JavaScript alone.

### Processing notes
- Large scanned PDFs can take significant time and memory on mobile because OCR runs page by page.
- OCR accuracy depends on scan quality, rotation, text size, and page layout.
- The complete-book mode can produce many lesson chunks and therefore many AI requests. Configure and use an AI provider with suitable quota; inspect extracted text before relying on generated study material.
