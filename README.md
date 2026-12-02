<a id="readme-top"></a>

<div align="center">

<a href="https://github.com/syedtaj7/EduSphere"><img src="docs/readme/hero.svg" width="100%" alt="EduSphere: Tools that make online classes more interactive"></a>

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">&nbsp;<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">&nbsp;<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain">&nbsp;<img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini">

Born from the shift to online classes. Five small tools for teachers and students in one Streamlit app.

[**Features**](#-features) · [**How it works**](#-how-it-works) · [**Quick start**](#-quick-start)

</div>

<img src="docs/readme/divider.svg" width="100%" alt="">

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 📝 DOC
Upload PDFs and ask questions about them (LangChain + vector search).

</td>
<td width="50%" valign="top">

### 📊 CSV Visualiser
Drop in a CSV or Excel file and explore it with charts.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🤚 AirBoard
Write on screen with hand gestures through your webcam (MediaPipe + cvzone).

</td>
<td width="50%" valign="top">

### 📈 YouTube Summarizer
Turn a lecture video's transcript into a short summary.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔀 Flow Charts
Generate Mermaid flowcharts from a description.

</td>
<td width="50%" valign="top">

### 🏠 One home
All tools in one multipage Streamlit app.

</td>
</tr>
</table>

<img src="docs/readme/divider.svg" width="100%" alt="">

## 🧭 How it works

```mermaid
flowchart TD
  H[🏠 Home]:::a --> D[📝 DOC · chat with PDFs]:::b
  H --> C[📊 CSV Visualiser]:::b
  H --> A[🤚 AirBoard · webcam]:::b
  H --> Y[📈 YouTube Summarizer]:::b
  H --> F[🔀 Flow Charts]:::b
  D & Y & F --> G[Gemini / LLM]:::a
  classDef a fill:#8b5cf622,stroke:#8b5cf6
  classDef b fill:#22d3ee22,stroke:#22d3ee
```

<img src="docs/readme/divider.svg" width="100%" alt="">

## 🚀 Quick start

```bash
git clone https://github.com/syedtaj7/EduSphere
cd EduSphere
pip install -r requirements.txt
# create a .env with your own keys (see below)
streamlit run "1_🏠_Home.py"
```

<details>
<summary><b>🔐 Environment variables</b></summary>

<br>

| Variable | What it's for |
|---|---|
| `GOOGLE_API_KEY` | Gemini API key |
| `OPENAI_API_KEY` | OpenAI API key (used by some tools) |

</details>

<details>
<summary><b>📁 Project structure</b></summary>

<br>

```text
"1_\360\237\217\240_Home.py"
"2_\360\237\223\235_DOC.py"
"3_\360\237\223\212_CSV_Visualiser.py"
"4_\360\237\244\232_AIRBOARD.py"
"5_\360\237\223\210_Youtube_Summerizer"
"6_\360\237\223\212_Flow_Charts.py"
.DS_Store
README.md
requirements.txt
```

</details>

<details>
<summary><b>🧱 Tech stack</b></summary>

<br>

<p align="center">
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain">
<img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini">
<img src="https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge&logo=google&logoColor=white" alt="MediaPipe">
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV">
<img src="https://img.shields.io/badge/ChromaDB-FF6446?style=for-the-badge" alt="ChromaDB">
</p>

</details>


<img src="docs/readme/divider.svg" width="100%" alt="">

<div align="center">
<sub>Made by <a href="https://github.com/syedtaj7">@syedtaj7</a> · <a href="#readme-top">Back to top ↑</a></sub>
</div>
