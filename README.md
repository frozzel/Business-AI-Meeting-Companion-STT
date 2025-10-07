# Business AI Meeting Companion STT

![Screen Shot](https://github.com/frozzel/Business-AI-Meeting-Companion-STT/blob/e916129e45ec8d3948f0613c8e3e2c43d47caf0a/screen1.png)

---

## Introduction
Imagine attending a business meeting where every conversation is captured by an advanced AI application.  
This application not only **transcribes discussions with high accuracy** but also **summarizes the meeting**, highlighting key points and decisions.  

In this project, we will:
- Use **OpenAI's Whisper** to transform speech into text.  
- Apply **IBM Watson's AI** to summarize and extract key insights.  
- Build a user-friendly interface with **Hugging Face Gradio**.  

---

## Learning Objectives

- Create a Python script to generate text using a model from the **Hugging Face Hub**.
- Identify key parameters that influence model outputs and switch between LLM models.
- Use **Whisper** to accurately convert lecture or meeting recordings into text.
- Implement **IBM Watson AI** to summarize transcriptions and extract critical points.
- Build an intuitive interface with **Gradio** for easy interaction.

---

## Technology Stack
- **Programming Language:** Python 3.10.12  
- **Speech-to-Text:** OpenAI Whisper  
- **Summarization & Insights:** IBM Watson AI  
- **Interface:** Hugging Face Gradio  
- **Workflow Management:** LangChain  

---

## Preparing the Environment

### Step 1: Create and activate a virtual environment
```bash
pip3 install virtualenv 
virtualenv my_env   # create virtual environment named my_env
source my_env/bin/activate   # activate environment
```

### Step 2: Install required libraries
```bash
pip install transformers==4.36.0 torch==2.1.1 gradio==5.23.2 langchain==0.0.343 ibm_watson_machine_learning==1.0.335 huggingface-hub==0.28.1
```
### Step 3: Install ffmpeg

```bash
sudo apt update
sudo apt install ffmpeg -y
```


