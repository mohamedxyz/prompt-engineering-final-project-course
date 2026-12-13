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
     - The notebook tries to download the PDF from osha.gov. In Colab the site blocks this
       (error 403), so it asks you to upload Source_Document/OSHA3404_Laboratory_Safety_Guidance.pdf.
     - All models are free and open (downloaded from Hugging Face). NO API KEY IS NEEDED.
  4. MANUAL_LABELS in section 14 already holds our labels for answers 1-4. If your answers differ,
     read them in section 13, update the labels and re-run sections 14-15.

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
  Source_Document/                the OSHA 3404 PDF
  Architecture_Diagram.png        system architecture
  Screenshots/                    screenshots and output of the working system (see its README)
  results/                        chunks.json, run_log.jsonl, test_results*.{json,csv} (generated)
  Final_Project_Report.docx       12-page report + Appendix A (full test answers and retrieved chunks)
  Presentation.pptx               15-slide presentation with animations (speaker notes included)
  images/                         figures and logos used in the report and slides

Results (real Colab run)
  Retrieval accuracy 4/4 = 100% | answers: 2 correct, 2 partially correct, 0 incorrect
  Refusals: 1 of 2 | tool calls: 2 of 2 passed every check
