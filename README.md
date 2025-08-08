# BolBhai – Voice AI Chatbot

A single-file Python voice assistant that listens for the wake-word **“jai”**, converts speech to text, generates a conversational reply with DialoGPT-medium, and speaks the response back.

## Core Features
- **Wake-word detection** – activates only on hearing “jai”.  
- **Live speech-to-text** – Google Web Speech API.  
- **Conversational model** – `microsoft/DialoGPT-medium` via 🤗 Transformers.  
- **Text-to-speech** – `gTTS` + native audio player (`afplay`, `start`, or `aplay`).  
- **Headless** – runs entirely in the terminal.

## Usage
```bash
pip install speechrecognition gtts transformers numpy
python BolBhai.py

| Spoken phrase  | Action                       |
| -------------- | ---------------------------- |
| “jai”          | Wake assistant               |
| “time”         | Returns current time (HH:MM) |
| “thank you”    | Random polite goodbye        |
| any other text | Conversational reply         |
