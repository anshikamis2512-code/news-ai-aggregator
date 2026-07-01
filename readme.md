# 📰 News AI Aggregator

An intelligent news aggregation tool that fetches real-time news articles on any topic, analyzes them using Google Gemini AI, detects media bias, and delivers a clean summary report — directly to your email!

---

## 🚀 Features

- 🔍 **Real-time News Fetching** — Pulls latest news articles from multiple sources using NewsAPI
- 🤖 **AI-Powered Analysis** — Uses Google Gemini AI to analyze and summarize news content
- ⚖️ **Bias Detection** — Identifies whether each news source is Positive, Negative, or Neutral
- 📊 **Sentiment Analysis** — Determines the overall tone of news coverage
- 📧 **Email Delivery** — Sends the complete report directly to your inbox
- 🌍 **Any Topic** — Works for any topic: politics, sports, technology, finance, and more

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|------------|
| Language | Python 3.x |
| News Source | NewsAPI |
| AI Model | Google Gemini 2.5 Flash |
| Email | SMTP (Gmail) |
| Environment | python-dotenv |

---

## 📁 Project Structure

```
news-ai-aggregator/
├── main.py          # Main application logic
├── .env             # API keys and email config (not pushed to GitHub)
├── .gitignore       # Ignores sensitive files
├── requirements.txt # Project dependencies
└── README.md        # Project documentation
```

---

## ⚙️ Setup & Installation

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/news-ai-aggregator.git
cd news-ai-aggregator
```

### 2. Create a virtual environment

```bash
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Mac/Linux
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Get your API Keys

- **NewsAPI Key** → [newsapi.org](https://newsapi.org) (Free tier: 100 requests/day)
- **Gemini API Key** → [aistudio.google.com](https://aistudio.google.com) (Free tier available)
- **Gmail App Password** → [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)

### 5. Create `.env` file

```
NEWS_API_KEY=your_newsapi_key_here
GEMINI_API_KEY=your_gemini_api_key_here
EMAIL_SENDER=your_gmail@gmail.com
EMAIL_PASSWORD=your_gmail_app_password
EMAIL_RECEIVER=receiver_email@gmail.com
```

### 6. Run the project

```bash
python main.py
```

---

## 📸 Sample Output

```
🚀 News AI Aggregator
============================================================
Kis topic pe news chahiye? (e.g., AI, Cricket, Elections): Elections

📰 'Elections' ke baare mein news fetch ho rahi hai...
✅ 5 articles mil gaye!

🤖 AI analysis kar raha hai... thoda wait karo!

============================================================
📊 NEWS REPORT: ELECTIONS
============================================================

📰 SOURCES FOUND:
1. The Times of India
   📌 Delhi SIR 2026: How to check your name in electoral roll
   🔗 https://economictimes.indiatimes.com/...

🤖 AI ANALYSIS:
----------------------------------------
1. NEUTRAL SUMMARY:
   The news covers varied global developments including electoral
   preparations in India and Nigeria...

2. KEY POINTS:
   • Electoral administrative processes are underway in India
   • A new political party has formed in Israel
   • Geopolitical tensions are high with U.S.-Iran truce at risk

3. BIAS ANALYSIS:
   • The Times of India: Neutral
   • Gallup.com: Neutral
   • Naturalnews.com: Negative

4. OVERALL SENTIMENT: Mixed
============================================================
✅ Report complete!
📧 Email successfully sent!
```

---

## 🔮 Future Improvements

- [ ] Support for multiple topics in one run
- [ ] Web dashboard using Flask or Streamlit
- [ ] Scheduled daily email reports
- [ ] Language support (Hindi, Spanish, etc.)
- [ ] Source credibility scoring system
- [ ] Export report as PDF

---

## 🙋‍♀️ Author

**Anshika mishra**
B.Tech CSE | Jaypee University Anoopshahr
- GitHub:anshikamis2512-code (https://github.com/anshikamis2512-code) 
- LinkedIn: https://www.linkedin.com/in/anshika-mishra-43508637a?utm_source=share_via&utm_content=profile&utm_medium=member_android
---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
