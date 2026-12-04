# AI-Powered HR Assistant

An AI-powered Human Resources Assistant built with **Python, LangChain, Google Gemini, and Gradio**. The assistant uses tool calling to retrieve employee information, check leave balances, generate interview questions, and answer company policy questions.

## Repository

[View Source Code on GitHub](https://github.com/Engineer-ZainabTaleb/AI-Powered-HR-Assistant)

## Demo
![HR Assistant Demo](images/hr_assistant.png)
![HR Assistant Demo](images/hr_assistant_demo.png)

## Features

- **Employee Information:** Retrieve employee details using an employee ID.
- **Leave Balance:** Check an employee's remaining leave days.
- **Interview Questions:** Generate interview questions for different job roles.
- **Company Policies:** Retrieve information about annual leave, sick leave, and working hours.
- **Conversation Memory:** Understand follow-up questions within a conversation.
- **Interactive Chatbot:** User-friendly interface built with Gradio.
- **Tool Calling:** Gemini automatically selects and invokes the appropriate HR tools.
- **Tracing:** LangSmith integration for monitoring and debugging interactions.

## Technologies Used

- Python
- Google Gemini
- LangChain
- LangSmith
- Gradio
- Google Colab

## Project Structure

```text
AI_Powered_HR_Assistant/
│
├── images/
│   └── hr_assistant_demo.png
│
├── AI_Powered_HR_Assistant.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation

1. Clone the repository:

```bash
git clone https://github.com/Engineer-ZainabTaleb/AI-Powered-HR-Assistant.git
```

2. Navigate to the project folder:

```bash
cd AI-Powered-HR-Assistant
```

3. Create and activate a virtual environment:

```bash
python -m venv venv
```

On Windows:

```bash
venv\Scripts\activate
```

4. Install dependencies:

```bash
pip install -r requirements.txt
```

5. Open the notebook in Google Colab or Jupyter Notebook.

## Configuration

The project requires API keys for:

- **Google Gemini API:** To access the Gemini language model.
- **LangSmith:** For tracing and monitoring (optional).

Configure your API keys securely using environment variables or Google Colab Secrets. Never upload API keys to GitHub.

## Testing

The assistant was tested with:

- Employee information retrieval.
- Leave balance queries.
- Interview question generation.
- Company policy retrieval.
- Invalid employee IDs.
- Follow-up questions using conversation memory.
- General HR questions.

All tested scenarios worked successfully.

## Important Note

This project uses a mock HR database and fictional company policies for demonstration and educational purposes. It is not connected to a real HR management system.

## Author

**Zainab Taleb**

Computer Engineering Graduate | AI & Software Development

- [LinkedIn](https://linkedin.com/in/zainab-taleb22/)
- [GitHub](https://github.com/Engineer-ZainabTaleb)
