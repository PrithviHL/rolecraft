# RoleCraft

RoleCraft is a local, DOCX-only workflow for tailoring a Word resume to a job description and drafting hiring-team outreach. It edits the original Word template to retain heading sizes, spacing, indentation, bullet styles, margins, and links. One submission returns a ZIP with the tailored resume, outreach drafts, and review notes.

[Try the public demo](https://rolecraft-atr5.onrender.com/#example) · [Download the fictional sample ZIP](https://rolecraft-atr5.onrender.com/sample-application.zip)

The two-page sample includes a formatted Word resume, two outreach drafts, and review notes. The Render site serves the example. Your own resume is processed on your computer by n8n, the Word template service, and Ollama.

## Run locally on a Mac

1. Install Git, Docker Desktop, and Ollama. Start Docker Desktop and Ollama.
2. Run:

   ```sh
   git clone https://github.com/PrithviHL/rolecraft.git
   cd rolecraft
   ollama pull qwen2.5:3b
   docker compose up -d
   ```

3. Open [local n8n](http://localhost:5678/), complete the local owner setup if prompted, and create a workflow. Choose **Import from File**, select `recruiting-workflow.json`, and save.
4. Click **Execute workflow** to open the test form. Upload an editable **Word .docx** under 5 MB, paste the job description, and enter up to eight hiring-team names separated by commas or new lines.
5. Open the downloaded ZIP and review the resume and outreach drafts before sending. Publish the workflow to use the production form.

## How it works

- The local template service reads the Word document and preserves its styles, margins, heading sizes, tabs, links, and bullet formatting. It keeps matching skills in recognized categories and ranks existing experience bullets and project blocks against the job description. Titles, dates, accomplishments, and metrics keep their original wording. Reordering and filtering can shift page breaks.
- n8n uses two structured calls to local Ollama for role metadata, review notes, and outreach drafts. The Word document uses source-backed text and formatting. Gmail is disabled and disconnected.
- Upload the original editable `.docx` when available. This bypasses PDF text extraction and OCR.

## Project files

- `recruiting-workflow.json` is the importable n8n workflow.
- `compose.yaml` launches n8n and the Word template service. Only n8n exposes a local port.
- `scripts/template_service.py` handles Word extraction and formatting-preserving tailoring.
- `web/` contains the public demo and its fictional sample ZIP. `render.yaml` specifies the Render static-site build.

Run `docker compose config --quiet` to validate Compose and `bash scripts/build-demo.sh` to verify and unpack the public sample assets. Keep personal resumes and drafts outside version control.

## Author

Built by [Prithvi Halagere Lokesha](https://prithvihl.github.io) · [GitHub](https://github.com/PrithviHL) · [LinkedIn](https://www.linkedin.com/in/prithvihl/)
