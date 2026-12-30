# AI Job Application Assistant

An n8n workflow that compares your skills with a job description using Google Gemini, then helps you based on the match score.

## Flow
Form -> Check Match -> Get Score -> Good Match?
- Score 60 or above: cover letter and 5 interview questions with sample answers
- Score below 60: missing skills and a 4 week learning plan

![Workflow](screenshots/workflow.png)

## Setup
1. In n8n, create a workflow and import `workflow.json`.
2. Open **Gemini Model** and add your own Google Gemini API key as a credential.
3. Click **Execute workflow**, fill in the form and submit.

## Sample Output
Good match example:

![Result](screenshots/result.png)

## Tools
n8n Cloud, Google Gemini (`gemini-3.5-flash-lite`)
