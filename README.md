# Clipchat-AI-Video-Assistant
AI Video assistant that transcribes YouTube videos, meeting videos or audio files, summarises them, extracts action items and lets you chat with the content using RAG.

# AI Video Assistant with RAG

Turns long videos and meeting recordings into searchable notes.

## Features
- YouTube URL or audio/video file input
- Transcription: Whisper (English), Sarvam AI (Hindi/Hinglish)
- AI title and summary
- Action items, decisions and open questions
- Chat with the transcript using RAG
- PDF and TXT export

## Tech Stack
Python, LangChain (LCEL), Whisper, Sarvam AI, Gemini AI, ChromaDB,
HuggingFace embeddings, Streamlit

## How It Works
Audio → Transcript → Summary and extraction
Transcript → Chunks → Embeddings → ChromaDB → Q&A
