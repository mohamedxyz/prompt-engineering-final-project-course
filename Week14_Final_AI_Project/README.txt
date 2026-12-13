LABSAFE: LABORATORY SAFETY ASSISTANT - Week 14 Final AI Project (Prompt Engineering LAB)
========================================================================================

What it is
  A Python RAG application that answers questions about the OSHA "Laboratory Safety
  Guidance" booklet (OSHA 3404), cites the page and chunk it used, refuses questions the
  document cannot answer, and uses a tool (dilution_calculator) through an agent step.

How to run (Google Colab)
  1. Open Project_Notebook.ipynb in Google Colab.
  2. Runtime > Change runtime type > T4 GPU (optional; CPU works but is slower).
  3. Runtime > Run all.
     - The PDF is downloaded automatically from osha.gov into Source_Document/.
       If that fails, the notebook asks you to upload the PDF.
     - All models are free and open (downloaded from Hugging Face). NO API KEY IS NEEDED.
  4. Read answers 1-4 in section 13, fill MANUAL_LABELS in section 14, re-run sections 14-15.

Components
  Text extraction : pypdf
  Chunking        : 800 characters, 150 overlap, per page (metadata: chunk_id, page, start_char, n_chars)
  Embeddings      : sentence-transformers/all-MiniLM-L6-v2
  Vector store    : FAISS IndexFlatIP (cosine similarity), top-k = 4, relevance threshold 0.35
  Language model  : Qwen/Qwen2.5-1.5B-Instruct (local)
  Tool            : dilution_calculator(stock_concentration, target_concentration, target_volume_ml)

Folder
  Project_Notebook.ipynb          complete source code
  Project_Notebook_output.ipynb   the same notebook with the real Colab run's output
  Source_Document/                the OSHA 3404 PDF (created when the notebook runs)
  Architecture_Diagram.png        system architecture
  Screenshots/                    screenshots of the working system
  results/                        chunks.json, run_log.jsonl, test_results*.{json,csv} (generated)
  Final_Project_Report.docx       12-page report + Appendix A (full test answers and retrieved chunks)
  Presentation.pptx               15-slide presentation with animations (speaker notes included)
  images/                         figures used in the report and slides
