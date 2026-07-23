# AI Evaluator Portfolio: Prompt Comparison and Human Evaluation

A practical AI evaluation project comparing two prompt configurations across 12 high-school educational tasks in biology, mathematics, physics, and history.

## Project objective

The project investigates whether a detailed, structured prompt produces better educational answers than a short, general prompt.

- **Prompt A:** a short request to explain a topic for a high-school student.
- **Prompt B:** a detailed prompt with audience, length, clarity, terminology, analogy, factuality, and formatting requirements.

## Evaluation approach

The project combines:

- response generation with **Gemini 2.5 Flash**;
- automatic evaluation with **Google Cloud Vertex AI**;
- human ratings on a 0–2 scale;
- direct preference labels: **A**, **B**, or **Tie**;
- error categorization;
- criterion-level and overall score analysis;
- visualizations with Matplotlib.

### Human evaluation criteria

1. Factual correctness  
2. Clarity  
3. Instruction following  
4. Educational usefulness  

## Main results

- Prompt B was preferred in **6 of 12 cases (50.0%)**.
- Prompt A was preferred in **2 cases (16.7%)**.
- **4 cases (33.3%)** were rated as ties.
- Both prompts received an average factual-correctness score of **2.00**.
- Prompt B received a higher clarity score: **2.00 vs. 1.67**.
- Prompt A received a higher instruction-following score: **2.00 vs. 1.75**.
- Prompt A received a slightly higher educational-usefulness score: **1.92 vs. 1.83**.
- Both prompts achieved the same overall average human score: **1.90 out of 2.00**.
- Three Prompt B responses exceeded the required 90–140 word limit.

## Key finding

The detailed prompt improved clarity, conciseness, and structure, but it did not improve the overall average human score. The results show a trade-off between concise, structured explanations and more detailed educational content.

## Repository contents

```text
.
├── ai_evaluator_portfolio.ipynb
├── ai_evaluator_portfolio_colab_export.py
├── README.md
├── requirements.txt
├── .gitignore
├── assets/
└── results/
```

## How to run

The easiest option is Google Colab.

1. Upload `ai_evaluator_portfolio.ipynb` to Google Colab.
2. Replace `YOUR_GOOGLE_CLOUD_PROJECT_ID` with your Google Cloud project ID.
3. Run the authentication cell.
4. Run the remaining cells in order.
5. Download the generated CSV files and place them in the `results/` folder.

## Tools

- Python
- Pandas
- Matplotlib
- Google Colab
- Google Cloud Vertex AI
- Gemini 2.5 Flash

## Limitations

- The dataset contains only 12 tasks.
- The ratings were completed by one human evaluator.
- Responses were not presented in blinded and randomized order.
- Prompt A and Prompt B had different levels of instruction complexity.

## Author

**Kseniia Antropova**  
AI Evaluation · LLM Quality · Human Rating · Data Analysis
