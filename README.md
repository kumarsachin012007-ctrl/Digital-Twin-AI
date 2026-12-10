# Digital Twin — Personal AI Career Assistant

An interactive AI persona built with **Gradio** and **Google Gemini** that answers questions about my background, education, projects, and technical experience in the first person.

## Features
- **Context-Grounded Persona:** Answers questions using my structured personal summary (`summary.txt`) and resume/profile (`linkedin.pdf`).
- **Agentic Tool Calling:** Executes custom Python tool functions (`tools.py`) in a multi-turn loop—such as recording visitor contact details or logging unanswered questions for follow-up.
- **Custom Gradio Interface:** Styled conversational UI with starter prompt examples (`styles.py`) for recruiters, peers, and collaborators.

## Tech Stack
- **Language:** Python 3.12
- **UI Framework:** Gradio
- **LLM API:** Google Gemini (`gemini-3.5-flash-lite`) via the OpenAI-compatible SDK
- **Environment Management:** `uv` & `python-dotenv`

## Project Structure
```text
twin/
├── app.py              # Main Gradio application and tool-calling chat loop
├── context.py          # System prompt assembly from profile documents
├── tools.py            # Function definitions and tool execution handlers
├── styles.py           # Custom CSS, JS, and starter chat examples
├── summary.txt         # Personal background and academic summary
├── linkedin.pdf        # Resume / LinkedIn profile document
└── requirements.txt    # Python dependencies for deployment