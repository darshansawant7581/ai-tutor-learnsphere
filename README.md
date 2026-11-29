# AI Tutor & Quiz Generator

An AI-powered assistant for educators and learners that:
- Simplifies complex lessons
- Generates quizzes with answers
- Extracts key learning concepts

## Features
- Student-friendly explanations
- Auto-generated quizzes
- Key concept extraction
- FastAPI backend + Streamlit frontend

## How to Run
1. Pull model:
   ollama pull mistral
2. Start backend:
   uvicorn backend.main:app --reload
3. Start frontend:
   streamlit run frontend/app.py




