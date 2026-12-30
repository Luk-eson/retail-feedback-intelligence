# Real-Time Retail Feedback Intelligence

A large language model reads customer reviews of an online fashion retailer and turns each one into a sentiment, a category, an urgency level, a summary, a reply to the customer and a note for the retail team. The project compares six prompt designs and derives a proposal for production use.

## About this project

- **Course:** capstone project in the MIT Applied AI and Data Science Program, November 2026
- **Dataset:** Women's E-Commerce Clothing Reviews, a public dataset on Kaggle with 23,486 reviews. It is not included in this repository.
- **Case:** ChicStyle, the retailer, is a fictional case from the course.

This is my own student work, not an official MIT publication.

## Results

- **Best prompt design:** Chain-of-Thought with business rules scored 0.94 out of 1. The other five designs scored 0.85 to 0.92 (50 test reviews, scored by a second model).
- **Unhappy customers found:** from the review text alone, the model identified 97 of 98 customers who would not recommend the product. It also raised 54 false alarms (500 random reviews, 89% accuracy compared with 80% for always predicting "recommended").
- **Speed and cost:** about 3 seconds per review. The proposed design costs at most USD 3.74 per 10,000 reviews at list prices.

## Approach

1. Clean and explore 23,486 reviews.
2. Test Zero-Shot, Few-Shot and Chain-of-Thought prompts, each in a basic and an enhanced version, on the same 50 reviews.
3. Score the outputs of `gpt-4o-mini` with `gpt-4o` as judge, and check the scores with rules, star ratings and statistics that need no LLM.
4. Predict on 500 reviews whether the customer recommends the product.
5. Estimate costs and benefits for three scenarios.

## Repository

| Path | Content |
|---|---|
| `notebooks/` | Full analysis with results |
| `data/README.md` | Where to get the dataset |

You can read the notebook with all results on GitHub without running it.

## Run it

You need Python 3.12 and an OpenAI API key. The commands are for Windows PowerShell.

```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
copy .env.example .env
```

Add your key to `.env`, save the dataset as described in `data/README.md` and open the notebook. A full run makes about 1,500 paid API calls.

OpenAI has announced that `gpt-4o-mini` and `gpt-4o` will be shut down in the API on 14 January 2027. After that date, a new run needs other models, and the results will differ.

## Limitations

- The test set for the prompt comparison is small (50 reviews, 10 per star rating). It shows patterns, not shares.
- The judge comes from the same model family as the model it evaluates.
- The additions in the proposed design have not been tested yet.
- The business case (about USD 1,300 to 24,500 net per month at 50,000 reviews, conservative and base scenario) rests on assumptions, not on data from a real company.

