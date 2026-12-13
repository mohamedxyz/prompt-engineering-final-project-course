# Prompt Engineering — Week 14 Final Project

**LabSafe (Laboratory Safety Assistant)**: a RAG + tool-using agent that answers lab-safety questions from the OSHA *Laboratory Safety Guidance* (OSHA 3404) PDF, cites the page it used, refuses questions the guide cannot answer, and uses a dilution calculator tool.

Al-Nahrain University · College of Information Engineering · Department of Artificial Intelligence and Automation
Prepared by Mohamed Ahmed Naji, Ali Hussain Ali and Murtada Mohamed Abd Nour · Supervised by Asst.Lec. Elaf A. Saeed

## What's in [`Week14_Final_AI_Project/`](Week14_Final_AI_Project/)

| File | What it is |
|---|---|
| `Project_Notebook.ipynb` | Complete source code. Open in Google Colab and choose **Run all**. No API key needed. |
| `Project_Notebook_output.ipynb` | The same notebook with the output of our real Colab run (T4 GPU) |
| `Final_Project_Report.docx` | 12-page report + Appendix A (all 8 test answers word for word, with retrieved chunks) |
| `Presentation.pptx` | 15-slide presentation with animations and speaker notes |
| `Architecture_Diagram.png` | System architecture |
| `Screenshots/` | Screenshots and output of the working system |
| `Source_Document/` | The OSHA 3404 PDF |

## Results (real Colab run)

- Retrieval accuracy: **4 / 4 = 100%**
- Answers: 2 correct, 2 partially correct, 0 incorrect
- Refusals: 1 of 2 (Q5 refused in its own words, so the exact-match check missed it)
- Tool calls: 2 of 2 passed every check (right tool, right numbers, run by Python, result used)
