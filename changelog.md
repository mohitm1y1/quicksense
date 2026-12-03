# QuickSense 1.0.1

- You can now enter your own Gemini or Groq API key in QuickSense settings, on the new Models and API tab. Choose the AI service first, then only that service's key and model boxes are shown.
- Online features are off until you answer a one-time privacy question.
- Long translations and long documents are split into parts so they no longer fail. Progress is spoken, for example "Processing part 3 of 10".
- The default Gemini model is updated, because Google retired the old one.
- AI settings are saved right away.
- EPUB books are read in the correct chapter order.
- Scanned PDFs now give a clear message.
- Safer reading of DOCX and EPUB files, with size limits.

# QuickSense 1.0.0

- First stable release of QuickSense.
- Fixed QuickSense failing to load in NVDA after adding PDF support.
- Added a QuickSense command layer. Press NVDA+Shift+Q, then T to translate or Ctrl+S to open settings.
- Added AI text summarization through Groq. Press S in the command layer, enter text, and select OK.
- Added Document Assistant. Press D in the command layer to work with TXT, DOCX, and PDF files: ask questions, summarize content, or convert locally between those formats.
- Added EPUB support to Document Assistant for reading and conversion.
- Fixed the QuickSense NVDA Settings panel layout and category placement.
- Kept only source and target language choices in the QuickSense category.
