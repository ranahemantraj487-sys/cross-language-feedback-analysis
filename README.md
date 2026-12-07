# Cross-Language Feedback Analysis

A Streamlit NLP application for language detection, translation, and sentiment analysis of customer feedback.

> **Attribution:** Originally published by mohammedriyashad — [https://github.com/mohammedriyashad/cross-language-feedback-analysis](https://github.com/mohammedriyashad/cross-language-feedback-analysis). Republished with permission. See [ATTRIBUTION.md](ATTRIBUTION.md). The original MIT licence is retained.

## Setup
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

## Notes
The original hosted demo URL and feature descriptions are preserved in the original project documentation below. Availability of the hosted demo and external NLP services may change.

---

🧠 Cross-Language Feedback Analysis using NLP

You can view my app on steamlit using the below link:
https://cross-language-feedback-analysis-lrbamxnkjbwdbcfvi4w9kb.streamlit.app/

🌍 Overview
Customer feedback often comes in multiple languages, making it hard for companies to understand global sentiments.
This project uses Natural Language Processing (NLP) to analyze feedback written in any language, automatically detect and translate it to English, and perform sentiment analysis to classify opinions as Positive, Negative, or Neutral.

Built with:
🐍 Python
🤖 Transformers & NLP (Hugging Face, TextBlob)
🌐 Streamlit for interactive web UI
☁️ Google Colab for training and experimentation

🚀 Features

✅ Automatic Language Detection — detects any input language using langdetect.
✅ Translation to English — uses deep-translator for accurate translation.
✅ Sentiment Analysis — classifies text using pretrained NLP models.
✅ Bulk Feedback Upload — analyze multiple comments at once (CSV upload).
✅ Streamlit Dashboard — clean UI for user interaction and visualization.
✅ Deployable on Streamlit Cloud or Hugging Face Spaces.

🧩 Project Architecture
cross-language-feedback/
│
├── app.py                     # Streamlit web app
├── requirements.txt            # Python dependencies
├── feedback_sample.csv         # Example input file
├── utils/                      # NLP helper functions (optional)
│   ├── translator.py
│   ├── sentiment.py
│
└── README.md     

How It Works
Step	Description
1️⃣	User enters feedback (or uploads CSV)
2️⃣	Language detected using langdetect
3️⃣	Text translated to English
4️⃣	Sentiment analyzed using TextBlob / Transformer
5️⃣	Results displayed with overall summary


💬 Future Enhancements
🗣️ Speech-to-text feedback input
🧠 Fine-tuned transformer-based sentiment model
📈 Multilingual visual analytics dashboard
🤝 Integration with real-time customer feedback APIs

License
This project is licensed under the MIT License.




