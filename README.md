# Sentiment Regex AI

Demonstrates how Regex (Regular Expressions) and Text Preprocessing dictate the success of an AI NLP model by preventing 'feature fragmentation'.

## How it works

Regex systematically strips non-linguistic noise (HTML, URLs, emojis). Without it, words fragment into hundreds of noisy variations, destroying the AI's mathematical weights.

## Getting started

```bash
git clone https://github.com/Indra-Rudraraju/sentiment-regex-ai.git
cd sentiment-regex-ai
pip install -r requirements.txt
```

Open `Sentiment_Regex_AI.ipynb` in Jupyter Notebook or VS Code.

## Notes

Because GenAI API providers charge per token, feeding uncleaned data wastes money and clutters the LLM's context window.
