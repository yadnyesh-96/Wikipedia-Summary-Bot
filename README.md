# 📖 Wikipedia Summary Bot (Python)

<p align="center">
  <img 
    src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=700&size=28&duration=2500&pause=600&color=00E5FF&center=true&vCenter=true&width=1000&lines=Wikipedia+Summary+Bot;Fetch+Summaries+from+Wikipedia;Python+%7C+CLI+%7C+Fun+Project" 
    alt="Wikipedia Summary Bot Animated Banner"
/>
</p>

---

## 📌 Project Overview
The **Wikipedia Summary Bot** is a **Python command-line project** that fetches **two-sentence summaries** from Wikipedia.  
It demonstrates **Python fundamentals, API integration, error handling, and CLI interactivity**.  

This project can be extended into **chatbots, web apps, or even voice assistants**, making it a great starting point for exploring **real-world Python applications**.  

---

## 🛠️ Tech Stack
- **Language**: Python 3  
- **Libraries**:  
  - `wikipedia` → Fetch summaries  
  - `random` → Friendly greetings  

---

## 📂 Repository Structure
Wikipedia-Summary-Bot/
│
├── README.md → Project overview
├── requirements.txt → Dependencies
├── src/ → Source code
│ └── wiki_bot.py
├── docs/ → Documentation (reports, abstract, ppt if any)
├── media/ → Screenshots / demo GIFs
└── tests/ → Future test cases


---

## 🚀 How to Run
```bash
git clone https://github.com/your-username/Wikipedia-Summary-Bot.git
cd Wikipedia-Summary-Bot
pip install -r requirements.txt
python src/wiki_bot.py

📑 Example Usage
Hi there!
Who would you like to learn about? (or type 'quit' to exit): Albert Einstein
Albert Einstein was a German-born theoretical physicist, widely acknowledged to be one of the greatest physicists of all time. He is best known for developing the theory of relativity.

✨ Features

Fetches Wikipedia summaries in 2 sentences

Handles disambiguation errors with multiple page options

Handles page not found errors

Friendly CLI with random greetings

📱 Applications

Quick educational summaries

Study helper for students

Base for chatbots or voice assistants

Demonstrates Python API usage

⚙️ Feature Implementation

get_wiki_summary() → fetches summaries & handles errors

wikipedia.DisambiguationError → suggests similar pages

wikipedia.PageError → informs if no page found

while True loop → continuous queries until user types quit

random.choice() → randomized greetings

🎥 Watch the Demo on YouTube
<p align="center"> <a href="https://youtu.be/your-video-link" target="_blank"> <img src="media/thumbnail.png" alt="Watch the video" width="600"/> </a> </p>
🔮 Future Improvements

Add speech-to-text support

Extend to Flask/Django web app

Option for custom summary length

Deploy as Telegram/Discord bot

🌐 Connect with Me
<p align="center"> <a href="https://www.linkedin.com/in/yadnynesh-dhangar" target="_blank"> <img src="https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin" alt="LinkedIn"/> </a> <a href="https://github.com/your-username" target="_blank"> <img src="https://img.shields.io/badge/GitHub-Follow-black?style=for-the-badge&logo=github" alt="GitHub"/> </a> </p>



