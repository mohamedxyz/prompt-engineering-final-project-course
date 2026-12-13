# Screenshots of the working system

From our Colab run (T4 GPU). Images 1–3 and 7 are screenshots taken in Colab. Images 4–6 are the real printed output of notebook section 13, redrawn with long lines wrapped so they can be read; the text is unchanged.

1. `1_extract_text.png`: section 3, 52 pages, 167,673 characters, no unreadable pages
2. `2_chunking.png`: section 5, 800/150 characters, 294 chunks, metadata per chunk
3. `3_retrieval.png`: section 7, retrieval with chunk ID, page and similarity score
4. `4_test2_answer.png`: test 2, grounded answer with sources
5. `5_test6_refusal.png`: test 6, correct refusal, no sources
6. `6_test7_tool_call.png`: test 7, model proposes the tool call (STEP 1), Python executes it (STEP 2)
7. `7_results_table.png`: section 14, results table and automatic retrieval and tool checks
