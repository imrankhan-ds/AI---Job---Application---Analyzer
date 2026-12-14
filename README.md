AI Job Application Analyzer using n8n and Google Gemini

Project Overview

The AI Job Application Analyzer is an automation project built using n8n and Google Gemini AI. It analyzes job application information, extracts important candidate details, and stores the results in a structured Data Table.

The project demonstrates how AI and workflow automation can reduce manual work in the recruitment process.

Project Objectives

- Automate the analysis of job application details.
- Extract candidate information using Google Gemini AI.
- Organize extracted information into structured fields.
- Store multiple candidate records automatically.

Tools & Technologies

- n8n: Workflow automation platform.
- Google Gemini API: AI-powered text analysis and information extraction.
- JSON: Structured data representation.
- Docker: Local n8n environment.
- Data Tables: Temporary storage for candidate records.

Workflow Architecture

Manual Trigger
      ↓
Edit Fields
      ↓
Google Gemini
      ↓
Edit Fields
      ↓
Data Table

How It Works

1. Manual Trigger: Starts the automation workflow.
2. Edit Fields: Provides sample job application text as input.
3. Google Gemini: Analyzes the application using AI and extracts candidate information.
4. Edit Fields: Organizes the extracted information into separate fields.
5. Data Table: Stores the extracted candidate details as new records.

Information Extracted

The workflow extracts the following details:

- Candidate Name
- Years of Experience
- Technical Skills
- Applied Job Role

Sample Output

Candidate Name| Experience| Skills| Applied Role
Rahul| 2 years| Python, SQL, Excel| Data Analyst
Aisha| 3 years| Python, SQL, Power BI| Business Analyst

Key Features

- AI-powered information extraction.
- Automated data organization.
- Dynamic field mapping using n8n expressions.
- Structured JSON output.
- Multiple candidate record storage.

Future Improvements

- Integrate Gmail Trigger to automatically detect incoming job applications.
- Extract information directly from email content.
- Store candidate information in Google Sheets or Excel.
- Add IF nodes for data validation.
- Introduce automated candidate categorization.

Learning Outcomes

Through this project, I gained practical experience with:

- Workflow automation using n8n.
- Connecting AI models through APIs.
- Prompt engineering.
- JSON data handling.
- Dynamic expressions and data mapping.
- Automating repetitive business tasks.

Project Status

Completed: Basic AI-powered job application analysis and Data Table storage.

Future Development: Gmail-triggered application processing and Google Sheets integration.

---

Created as a hands-on project to explore AI-powered workflow automation and practical business applications.
