[README_CREW_AI_RESEARCH.md](https://github.com/user-attachments/files/21545025/README_CREW_AI_RESEARCH.md)
# 🤖 AI Research Paper Companion using CrewAI

Your personal AI assistant for exploring, understanding, and planning research—built with **CrewAI**, powered by **OpenAI**, and presented through a clean **Gradio** interface.

---

## 🚀 Project Overview

**AI Research Paper Companion** is a multi-agent system that helps researchers, students, and academicians to:
- Understand complex topics
- Discover relevant literature
- Identify gaps in research
- Generate structured outlines for new research ideas

---

## 🧠 Agents

This system uses **CrewAI** to coordinate the following specialized agents:

| Agent Name       | Role |
|------------------|------|
| 🧾 Topic Explainer | Breaks down user input into digestible summaries with context |
| 🔍 Literature Finder | Uses APIs to locate related papers (e.g., ArXiv, Semantic Scholar) |
| 🚧 Gap Analyzer | Identifies missing angles or underexplored areas in the topic |
| 📋 Outline Generator | Creates a draft research outline based on identified gaps |

---

## 🛠️ Tech Stack

- **[CrewAI](https://docs.crewai.com/)** – Agent orchestration framework
- **OpenAI GPT Models** – Summarization and reasoning
- **Gradio** – UI for user interaction
- **ArXiv / Semantic Scholar APIs** – Paper search
- **Python (Jupyter Notebook)** – Workflow prototyping
- **`.env` file** – Secure key management

---

## 🎮 How to Run the Project

1. **Clone the Repository**  
   ```bash
   git clone https://github.com/your-username/AI-Research-Paper-Companion.git
   cd AI-Research-Paper-Companion
   ```

2. **Install Dependencies**  
   ```bash
   pip install -r requirements.txt
   ```

3. **Set API Keys**  
   Create a `.env` file (already provided) and add your OpenAI key:
   ```
   OPENAI_API_KEY=your_key_here
   ```

4. **Run the Gradio App**  
   Open the notebook or run:
   ```bash
   python app.py
   ```

---

## 🧪 Features Demo (via Gradio UI)

- 🔘 Input your research topic
- 📚 Get summaries of top related papers
- 🧠 View gaps and underexplored areas
- 📝 Receive an auto-generated research outline

---

## 📌 Use Cases

- Research planning & ideation
- Academic literature reviews
- Thesis brainstorming
- Learning companion for students

---

## 🧭 Future Roadmap

- PDF ingestion & long-form paper summarization
- Integration with Zotero, Mendeley
- Multi-turn conversation history
- Export outlines as LaTeX or Word

---

## 📜 License

MIT License – use, modify, and share freely!

---

## 🙌 Credits

Built using [CrewAI](https://crewai.com/), [Gradio](https://www.gradio.app/), and [OpenAI GPT models](https://openai.com).

