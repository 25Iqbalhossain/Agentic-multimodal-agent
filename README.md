# 🧠 ChatBot_Speech_Recognization_With_Image

A multimodal, agentic AI chatbot that understands and responds to **text**, **speech**, and **images** using multiple LLMs. This project combines real-time voice input, image analysis, and natural language understanding to deliver rich, context-aware conversations.

---

## 🚀 Features

- 🗣️ **Speech Recognition**  
  Converts user voice input into text using integrated speech-to-text engines.

- 🖼️ **Image Understanding**  
  Accepts image input and extracts context using vision-enabled LLMs.

- 💬 **Text-Based Chat**  
  Handles natural language queries with multi-model reasoning.

- 🧠 **Multi-LLM Routing**  
  Uses Groq, MCP, and other hosted models for specialized tasks like summarization, captioning, and dialogue generation.

- 🎙️ **Voice Response (TTS)**  
  Converts chatbot replies into natural-sounding speech using ElevenLabs.

- ⚙️ **FastAPI Backend**  
  Modular endpoints for speech, image, and text processing.

---

## 🧩 Agentic Workflow

1. **Input**: User provides voice, image, or text.
2. **Recognition**: Speech is transcribed; images are parsed.
3. **Reasoning**: LLMs process input via MCP routing.
4. **Response**: Output is returned as text and optionally synthesized as audio.

---

## 📦 Tech Stack

- `FastAPI` – Backend framework  
- `SpeechRecognition` – Voice input handling  
- `OpenCV` / `Pillow` – Image preprocessing  
- `LangChain` + `MCP` – Multi-agent LLM orchestration  
- `Groq`, `Anthropic`, `Ollama` – LLM providers  
- `ElevenLabs` – Text-to-speech synthesis  
- `Gradio` – Optional frontend interface

---

## 🔐 Environment Variables

Create a `.env` file with the following keys:

```env
GROQ_API_KEY=
ANTHROPIC_API_KEY=
ELEVENLABS_API_KEY=
OLLAMA_HOST=http://localhost:11434
```
git clone https://github.com/25Iqbalhossain/ChatBot_Speech_Recognization_With_Image.git
cd ChatBot_Speech_Recognization_With_Image
python -m venv venv
source venv/Scripts/activate  # or . venv/bin/activate on Unix
pip install -r requirements.txt

## 🎧 Sample Interaction
🖼️ Upload an image of a news article
🗣️ Ask: “Summarize this for me”
🤖 Response: “The article discusses recent developments in AI regulation…”
🔊 Audio playback begins




## 📜 License
MIT License




