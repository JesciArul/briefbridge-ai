# BriefBridge AI
Turns a vague client request into a reviewable project brief.

**Team:** jessyjescinthaarul (Jescintha Arul)

## What works
- Labels details as Confirmed, Assumed or Missing
- Flags some common conflicts
- Lists questions in a fixed priority order
- Edit, approve and download the brief as text

## How it works
One static page (HTML, CSS, JavaScript). Analysis uses keyword rules in the browser, not an LLM. No data is sent to a server.

## Limitations
English only, limited vocabulary, can miss or misread details. A person must review the result.

## Run
Open `index.html` in a browser.

## Next
LLM-based extraction, FastAPI backend, saved revisions, PDF/DOCX export.

Built with AI assistance.
