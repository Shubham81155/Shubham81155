# Hi 👋, I'm Shubham Pandey

### AI/ML + Three.js | Interactive 3D, on-device AI and LLM apps

<p align="center">
  <a href="https://portfolioshubhampandey.vercel.app"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" /></a>
  <a href="https://linkedin.com/in/shubhampandey27"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:shubham81155@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

<p align="center">
  <a href="https://github.com/Shubham81155/3D-animated-room"><img alt="A voxel room swirling from a Minecraft world into a medieval one" src="https://raw.githubusercontent.com/Shubham81155/3D-animated-room/HEAD/docs/screenshots/vortex.jpg" width="80%" /></a>
</p>

## About me

- 🧊 I build 3D browser experiences with Three.js and connect them to AI models that run locally: speech, depth estimation and small language models
- 💻 Software Development Intern at IFQM (September 2026 – Present)
- 🎓 MCA student at Jain (Deemed-to-be University), Bengaluru; BCA in Data Science from Acharya Institutes
- ☁️ I also build data pipelines with Azure, Databricks and PySpark

## Featured: AI + Three.js

### 🪐 [Gamma: a 3D explainer you can talk to](https://github.com/Shubham81155/Gamma-explainer)

**Three.js · Vite · WebXR · Python · Whisper (ONNX Runtime) · Ollama · Piper**

| | |
|---|---|
| ![The CPU topic running an instruction, with the die exposed and every part labelled](https://raw.githubusercontent.com/Shubham81155/Gamma-explainer/HEAD/docs/screenshots/cpu-running-instruction.webp) | ![The Solar System with labelled planets, the asteroid belt and the Milky Way](https://raw.githubusercontent.com/Shubham81155/Gamma-explainer/HEAD/docs/screenshots/solar-system-overview.webp) |

- Teaches the Solar System and the CPU in 3D, guided by a voice assistant that runs entirely on your own machine
- Voice pipeline: Whisper speech-to-text, scripted lesson rules, a local LLM (`qwen2.5:1.5b`) and Piper text-to-speech
- Retrieval over NASA and Wikipedia passages using MiniLM embeddings, with sources shown and answers checked against the retrieved text
- CPU scene with 74 tappable parts in eight layers, plus a Build a PC mode
- WebXR mode for placing the solar system on a real surface from Android Chrome

### 🌀 [Animated Room](https://github.com/Shubham81155/3D-animated-room)

**Three.js · Transformers.js · Depth Anything V2 · WebGPU / WASM · Vosk**

| | |
|---|---|
| ![Cyberpunk world: rainy neon city behind a glowing cat, mirrored in a wet floor](https://raw.githubusercontent.com/Shubham81155/3D-animated-room/HEAD/docs/screenshots/cyberpunk.jpg) | ![Ocean world: rolling reflective water, a buoy and a setting sun](https://raw.githubusercontent.com/Shubham81155/3D-animated-room/HEAD/docs/screenshots/ocean.jpg) |

- Morphs a voxel room between Minecraft, medieval, cyberpunk and ocean worlds, drawn as one `InstancedMesh` of 12,000 voxels
- Camera mode maps your real room into voxels with an in-browser depth model, using WebGPU with a WASM fallback
- On-device voice commands switch worlds; camera and microphone data never leave the browser

### 🚀 [Hands-on Lessons](https://github.com/Shubham81155/hands-on-lessons)

**Three.js · JavaScript · gpt-tokenizer**

| | |
|---|---|
| ![A sentence cut into GPT-4 tokens](https://raw.githubusercontent.com/Shubham81155/hands-on-lessons/HEAD/docs/screenshots/tokenization-try.jpg) | ![A rocket firing its engine above a landing pad](https://raw.githubusercontent.com/Shubham81155/hands-on-lessons/HEAD/docs/screenshots/motion-rocket.jpg) |

- Four interactive 3D lessons: how AI reads words, laws of motion, thermodynamics and Fibonacci
- The AI lesson covers tokens and byte pair encoding, and splits your own sentence into GPT-4 tokens
- The two physics lessons have 13 slides each, with predictions to make and stars to win

## More AI/ML

| Code Builder | AI Chatbot |
|---|---|
| ![Code Builder web page: file list, code editor, and a live preview of a generated tic-tac-toe game](https://raw.githubusercontent.com/Shubham81155/Code_builder/HEAD/resources/web_editor.png) | ![A chat showing a Python function in a code block, with saved chats in the sidebar](https://raw.githubusercontent.com/Shubham81155/Chatbot/HEAD/docs/screenshots/chat.png) |

| Project | What it does | Built with |
|---|---|---|
| [Code Builder](https://github.com/Shubham81155/Code_builder) | Planner, architect and coder agents turn a plain-language request into a project, file by file | LangGraph, LangChain, Groq |
| [AI Chatbot](https://github.com/Shubham81155/Chatbot) | One chat interface over a local model, OpenAI, Grok or Gemini | FastAPI, Transformers, PyTorch |
| [Crop Yield Prediction](https://github.com/Shubham81155/Croper) | Predicts yield from soil, weather and farming inputs (R² 0.85 in the notebook) | scikit-learn, Streamlit |
| [ML notebooks](https://github.com/Shubham81155/AIGS_Internship) | Classification, regression, clustering, PCA and t-SNE from the Edunet internship | scikit-learn, Jupyter |

## Data engineering

| Project | Built with |
|---|---|
| [E-Commerce Data Platform](https://github.com/Shubham81155/E-Commerce-Data-Engineering-Platform) | Azure Data Factory, Databricks, Delta Lake, Terraform |
| [Healthcare RCM Platform](https://github.com/Shubham81155/healthcare-rcm-data-engineering-platform) | Azure Data Factory, Databricks, Delta Lake, Azure SQL |
| [Uber Ride Data Pipeline](https://github.com/Shubham81155/Uber-Real-Time-Data-Engineering-Pipeline) | Python, Databricks notebooks |
| [Spotify Pipeline on Azure](https://github.com/Shubham81155/Spotify-Data-Engineering-Pipeline-on-Azure) | Databricks, SQL, CDC |
| [Modern Data Warehouse](https://github.com/Shubham81155/Modern-Data-Warehouse-Analytics-Solution) | SQL Server, T-SQL |

## Tech stack

**3D and web**

![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)
![WebXR](https://img.shields.io/badge/WebXR-5A29E4?style=for-the-badge)
![WebGPU](https://img.shields.io/badge/WebGPU-005A9C?style=for-the-badge&logo=webgpu&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)

**AI/ML**

![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![ONNX Runtime](https://img.shields.io/badge/ONNX_Runtime-005CED?style=for-the-badge&logo=onnx&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)

**Data**

![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge)

## GitHub stats

<p align="center">
  <img alt="Repositories per language" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Shubham81155&theme=tokyonight" />
</p>
<p align="center">
  <img alt="GitHub contribution streak" src="https://streak-stats.demolab.com?user=Shubham81155&theme=tokyonight" />
</p>
