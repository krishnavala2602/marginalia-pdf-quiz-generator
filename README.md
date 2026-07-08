Marginalia — a single HTML file that turns any PDF into a quiz, no API key required.
Just double-click the file to open it in your browser (or double-click to run it locally — no install, no server, no key).
How it actually works (no LLM involved):

Reads your PDF's text layer in-browser with pdf.js
Splits it into sentences, scores words by frequency/capitalization/structure to find "key terms"
Builds fill-in-the-blank multiple choice and true/false questions from those sentences, generating distractors from other terms in the same document
All processing happens locally in JavaScript — your PDF's content never leaves your machine

Features:

Drag-and-drop upload, adjustable question count (5–25), question type mix, and difficulty
Live processing steps while it reads/parses your PDF
Keyboard shortcuts (1–4 to answer, Enter to continue)
Score ring + full answer review at the end, with page references
Retake with freshly shuffled questions, or swap in a new PDF
Light/dark toggle
