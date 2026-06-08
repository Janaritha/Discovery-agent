# Discovery Agent 🕵️

**Agent by Janaritha**  
**Badge:** Agent 3 • Discovery Agent

Discovery Agent is a professional AI agent application that reads uploaded business documents and extracts enterprise systems, tools, platforms, databases, APIs, cloud services, business processes, and integration gaps. It relies on document processing, prompt engineering, JSON validation, structured extraction, and report generation using the `gemini-1.5-flash` model.

## Features

- **Level 1: Enterprise System Discovery:** Extract systems, tools, platforms, databases, cloud services, APIs, and integrations from uploaded documents.
- **Level 2: Business Process & Integration Gap Analysis:** Analyze workflows, business processes, system dependencies, and missing integrations.
- **Level 3: Connector Generation:** (Coming Soon) Generate integration connector code and deployment-ready documentation.
- **Supported Formats:** PDF, TXT, DOCX, CSV, XLSX
- **Sample Demos:** Test the UI and schema extraction instantly without needing a Gemini API key.
- **Export Capabilities:** Download structured JSON or formatted Markdown reports.

## Tech Stack
- **Frontend & App Framework:** Streamlit
- **AI & LLM:** Gemini API (`gemini-1.5-flash`) via `google-generativeai`
- **File Parsing:** `PyPDF2` (PDFs), `python-docx` (Word), `pandas` & `openpyxl` (CSV/Excel)
- **Validation:** JSON parsing against specific schemas (`pydantic` supported architecture)

## How to Run

1. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

2. **Run the Application**
   ```bash
   python -m streamlit run app.py
   ```
   The application will start and open your browser automatically.

## How to Test

### Testing Sample Demos (No API Key Required)
1. Run the app and click **Start Discovery**.
2. Go to **Level 1** or **Level 2** using the top navigation buttons.
3. Scroll down and click **Try Level X Sample Demo**.
4. The app will render a mock report based on the provided sample text, verifying the UI rendering and export functions.

### Testing Real Analysis (API Key Required)
1. Provide your **Gemini API Key** in the sidebar.
2. Go to **Level 1** or **Level 2**.
3. Upload a supported document (e.g., `sample_docs/sample_discovery_document.txt`).
4. Click the **Analyze** button.
5. Review the AI-generated results, metrics, and generated badges.
6. Test exporting the result via JSON and Markdown download buttons.

## JSON Schema Overview
- **Level 1:** Extracts `systems` (name, category, purpose, criticality, confidence, etc.).
- **Level 2:** Extracts `business_processes` (workflow steps, systems involved), `integrations` (type, data flow, status), and `integration_gaps` (priority, impact, recommendations).

## Error Handling
- The app gracefully falls back if an unsupported file type is uploaded.
- If text cannot be parsed, it alerts the user.
- If an API key is missing or invalid, a Gemini API request failure error is cleanly displayed without breaking the app.

## Future Improvements
- Implement the backend logic for **Level 3** Connector Generation.
- Add support for larger documents using embeddings and vector search (RAG).
- Introduce diagram generation (e.g., Mermaid.js) based on extracted workflows.
