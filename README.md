# AI Meeting Companion: Speech-to-Text

Upload a meeting recording and get a transcript back. The app runs OpenAI's Whisper model locally through Hugging Face Transformers, splits long audio into 30-second chunks, and shows the result in a simple Gradio web app. It's the first stage of a meeting assistant; LLM summaries are the next step (see below).

![Screenshot](https://github.com/frozzel/Business-AI-Meeting-Companion-STT/blob/e916129e45ec8d3948f0613c8e3e2c43d47caf0a/screen1.png)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![Whisper](https://img.shields.io/badge/Whisper_(tiny.en)-412991?style=flat-square&logo=openai&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Gradio](https://img.shields.io/badge/Gradio-F97316?style=flat-square&logo=gradio&logoColor=white)

## How it works

```mermaid
flowchart LR
    A["Meeting audio<br/>(upload)"] --> G["Gradio web app"]
    G --> P["Transformers pipeline<br/>automatic-speech-recognition"]
    P --> W["Whisper tiny.en<br/>30-second chunks, batch of 8"]
    W --> T["Transcript"]
    T -.-> N["Next: LLM summary<br/>key points · decisions · action items"]
```

## Files

- **`speech2text_app.py`**: the Gradio app. Upload audio, get the transcript (runs on port 7860).
- **`simple_speech2text.py`**: the same Whisper pipeline as a plain script on a sample file.
- **`hello.py`**: a minimal Gradio example used to set up the interface.

## Run it locally

```bash
git clone https://github.com/frozzel/Business-AI-Meeting-Companion-STT.git
cd Business-AI-Meeting-Companion-STT
pip install transformers torch gradio
python speech2text_app.py     # open http://localhost:7860
```

## Roadmap

1. Send the transcript to an LLM (watsonx or OpenAI) with a prompt that pulls out key points, decisions and action items.
2. Switch to a larger Whisper model for better accuracy on long meetings.
3. Speaker labels, so the summary says who said what.

---
Built by [Dennis Hickox](https://linkedin.com/in/dennis-hickox-1b0a10227) as part of the IBM AI Developer program
