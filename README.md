# Intent-Aware Question Answering with RAG and LLMs

**Team QueryMeThis - Ramya Subramanian & Shreyash Verma | NIT Tiruchirappalli**

A two-stage question-answering pipeline that classifies user question intent before routing to retrieval-augmented generation (RAG) and evaluating faithfulness on paraphrased multi-hop questions.

## Scope & Contribution

- **Intent Classification (Ramya Subramanian):** Built a question-intent classifier on the TREC dataset using TF-IDF and question-word features with a tuned linear SVM, reaching **87.4% accuracy** and **0.869 macro-F1**.
- **Retrieval, Generation & Evaluation (Shreyash Verma):** Built the sparse/dense retrieval pipeline, LLM generation, and RAGAS-style evaluation on 500 paraphrased HotpotQA questions.
- **Combined Pipeline Impact:** Adding retrieval improved answer accuracy from **18.0% to 73.5%** and reduced hallucinated answers from **74.2% to under 3.4%**.

## Key Evaluation Plots

![Intent Classifier Evaluation](images/intent_classifier_evaluation.png)

![Accuracy Delta and Hallucination Rate](images/accuracy_delta_and_hallucination_rate.png)

## Repository Contents

- `notebook/intent_rag_llm_colab_v8.ipynb` - Complete Colab notebook.
- `report.pdf` - Project report.
- `report/` - LaTeX source files for the report.
- `images/` - Evaluation plots for intent classification, retrieval, and end-to-end RAG metrics.
