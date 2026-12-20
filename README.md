# Discord Quiz Bot

A Discord bot for my AI learning class — concept-based quizzes, flashcards and an AI assistant that answers only from class material.

## What it does

- **On-demand quiz** — a student types `start quiz` and gets 70 concept-based questions, 90 seconds each, like the real exam format
- **Instant feedback** — after every answer, the correct answer with a short reason, then straight to the next question
- **Domain-wise report** — at the end, score by exam domain, weak areas highlighted, wrong questions listed with correct answers
- **Hourly quiz and flashcard** — one question and one flashcard every hour to keep practice going
- **Daily quiz** — 5 questions every morning
- **AI assistant in #questions** — answers only AI and class-material questions, refuses unrelated topics, replies in Roman Urdu when asked in Roman Urdu
- **Safety limits** — 30 questions per hour per student, 1,000 character limit, links blocked, uploads teacher-only

## Question bank

Questions are predefined in a database inside the bot, so quizzes never depend on an AI API limit. The bank is built from the Agent Factory book, Anthropic foundation material and class resources, plus open-source CCAO-F question sets used under their MIT licences with sources named.

Questions are concept-based: scenario and understanding questions, not lines copied from a book. Nobody can memorise a whole book — the point is to understand.

## Tech

- Python, Discord REST API polling
- Runs 24/7 on a small free-tier cloud instance
- Zero budget: free models and free hosting only
