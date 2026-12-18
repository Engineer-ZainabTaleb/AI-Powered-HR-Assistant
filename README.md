# AI-Powered HR Assistant

An AI-powered Human Resources Assistant developed using **Python, LangChain, Google Gemini, and Gradio**. The application uses LLM-based tool calling to handle common HR tasks, including employee information retrieval, leave balance inquiries, interview question generation, and company policy assistance.

The project demonstrates how Large Language Models can interact with external tools to provide structured and context-aware responses.

## Project Demo

![HR Assistant Interface](images/hr_assistant.png)

![HR Assistant Demo](images/hr_assistant_demo.png)

## Key Features

- **Employee Information Retrieval:** Retrieve employee details using an employee ID.
- **Leave Management:** Check remaining leave balances.
- **Interview Question Generation:** Generate role-specific interview questions.
- **Company Policy Assistance:** Answer questions about annual leave, sick leave, and working hours.
- **Tool Calling:** Use Gemini to identify and invoke the appropriate HR tool based on user requests.
- **Conversation Memory:** Maintain conversational context to handle follow-up questions.
- **Interactive Interface:** Provide a conversational experience through Gradio.
- **Tracing and Monitoring:** Integrate LangSmith to trace and debug application interactions.

## Technical Architecture

The application follows a tool-based AI workflow:

1. The user submits a question through the Gradio interface.
2. LangChain manages the interaction with the Google Gemini model.
3. Gemini determines whether an available HR tool is needed.
4. The selected tool retrieves or generates the requested information.
5. The result is returned to the model and presented to the user.
6. LangSmith provides tracing and monitoring of interactions.

## Technologies Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| LLM | Google Gemini |
| AI Framework | LangChain |
| Interface | Gradio |
| Monitoring | LangSmith |
| Environment | Google Colab |

## Project Structure

```text
AI_Powered_HR_Assistant/
│
├── images/
│   ├── hr_assistant.png
│   └── hr_assistant_demo.png
│
├── AI_Powered_HR_Assistant.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Engineer-ZainabTaleb/AI-Powered-HR-Assistant.git
```

### 2. Navigate to the Project Directory

```bash
cd AI-Powered-HR-Assistant
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure API Keys

The application requires a Google Gemini API key.

LangSmith credentials can also be configured to enable tracing and monitoring.

Store API keys securely using environment variables or your notebook environment's secret-management features. Never commit credentials to GitHub.

### 6. Run the Project

Open `AI_Powered_HR_Assistant.ipynb` using Google Colab or Jupyter Notebook, configure the required credentials, and execute the notebook cells.

## Testing

The assistant was tested using different HR-related scenarios:

- Employee information retrieval.
- Leave balance inquiries.
- Interview question generation.
- Company policy questions.
- Invalid employee ID handling.
- Follow-up questions using conversation memory.
- General HR-related questions.

## Data and Security Considerations

- The project uses a mock HR database containing fictional employee information.
- Company policies are fictional and intended for demonstration purposes.
- The application is not connected to a real HR management system.
- Employee ID lookup should not be considered production-grade authentication or authorization.
- Real-world deployment would require identity verification and authorization checks to prevent unauthorized access to employee information.

## Future Improvements

- Implement authenticated employee access and role-based authorization.
- Expand HR tools and supported workflows.
- Improve error handling and response validation.
- Deploy the application as a standalone web service.

## Author

**Zainab Taleb**

- [LinkedIn](https://linkedin.com/in/zainab-taleb22/)
- [GitHub](https://github.com/Engineer-ZainabTaleb)
