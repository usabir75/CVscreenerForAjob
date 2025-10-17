# 📄 AI-Powered CV Screening Automation (n8n Project)

This project automates the process of shortlisting job candidates using **AI and automation**.  
It solves the common HR problem of **manually reviewing hundreds of CVs** for a single job position — saving time and improving hiring efficiency.

---

## 🚀 Overview

The workflow automatically:
1. **Receives job applications via email** (triggered by specific subject lines like “SEO Expert CV”).
2. **Extracts the PDF CV**, converts it into text, and passes it to an **AI agent**.
3. The **AI evaluates the CV** based on predefined parameters (like keyword research, on-page SEO, technical SEO, etc.) and assigns a **score from 1 to 100**.
4. The results — including **candidate name, email, score, and remarks** — are stored in **Google Sheets**.
5. Candidates scoring **≥ 70** are **automatically emailed to the HR team** for further review.

This project is designed in **n8n** and can be adapted for **any job role** by changing the AI system prompt.

---

## 🎥 Project Demonstration Video

You can watch the full walkthrough video here:  
👉 [**Watch on Loom**](https://www.loom.com/share/1a34895490044f3a888feac215edfe94?sid=81a5cac1-cb15-47cb-a308-b1f7ec9dca4c)


---

## 🧠 Tech Stack

- **n8n** (Automation platform)  
- **OpenAI Chat Model** (AI CV evaluation)  
- **Google Sheets** (Data storage)  
- **Gmail API** (Email triggers and notifications)

---

## 👨‍💻 Author

**Usman Sabir**  
AI Automation Student | SEO Expert | Problem Solver  
Instructor: **Sir Zafar Iqbal**

---

## 💡 Future Enhancements

- Add HR dashboard for candidate summaries  
- Integrate WhatsApp or Slack notifications for high-scoring candidates  
- Support for multiple job roles dynamically
