# 📚 Advanced AI E-learning Assistant

An AI-powered E-learning Assistant built using n8n, Google Gemini AI, Gmail, and Google Sheets.

This project automates personalized learning guide generation, quiz creation, email notifications, and student learning record management.

## 🚀 Features

- AI-powered personalized learning guides.
- Automatic quiz generation.
- 5 Multiple Choice Questions (MCQs).
- 4 options for each question.
- Correct answers with explanations.
- Automated Gmail notifications.
- Google Sheets student record management.
- No-code workflow automation.

## 🛠️ Technologies Used

- n8n
- Google Gemini AI
- Gmail
- Google Sheets
- HTTP Request API

## 🔄 Workflow Architecture

```text
Manual Trigger
      ↓
Student Learning Details
      ↓
Ask Gemini AI Tutor
      ↓
Format Learning Guide
      ↓
AI Quiz Generator
      ↓
Format Quiz
      ↓
Send Learning Guide & Quiz Email
      ↓
Save Student Progress to Google Sheets
```

## ⚙️ How It Works

1. Student enters their learning details.
2. Gemini AI generates a personalized learning guide.
3. AI creates a quiz based on the selected topic.
4. Quiz questions and answers are formatted.
5. Gmail sends the learning guide and quiz.
6. Google Sheets stores student learning records.

## 📊 Google Sheets Tracking

The workflow stores:

- Student Name
- Subject
- Topic
- Learning Guide
- Quiz Data
- Quiz Score
- Completion Status
- Date

Note: Quiz score and completion status require additional scoring and progress-tracking steps.

## 🔐 Requirements

- n8n account
- Google Gemini API Key
- Gmail account
- Google Sheets account

**Security:** Never upload API keys or credentials to GitHub.

## 🔮 Future Improvements

- Automatic quiz evaluation.
- Student performance reports.
- Learning progress dashboard.
- Daily learning reminders.
- Personalized AI learning recommendations.

## 👨‍💻 Author

**Aditya Rokade**

AI Automation Developer | No-Code AI Builder

## ⭐ Project Goal

To make online education smarter, easier, and more accessible through AI and workflow automation.
