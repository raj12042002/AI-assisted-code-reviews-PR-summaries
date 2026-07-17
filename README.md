# AI-assisted-code-reviews-PR-summaries
An AI-assisted Code Reviews &amp; PR Summaries project is an excellent portfolio project for AI Engineer, GenAI Engineer, or DevOps Engineer roles. Below is a production-style architecture, recommended tools, and example source code.

# Project: AI-Assisted Code Reviews & PR Summaries
Objective

Automatically:

Review Pull Requests
Detect bugs and code smells
Suggest improvements
Generate PR summaries
Explain code changes
Comment directly on GitHub PRs


Architecture
Developer
      │
      ▼
 GitHub Pull Request
      │
      ▼
 GitHub Webhook
      │
      ▼
 FastAPI Backend
      │
      ▼
 LangChain / LangGraph
      │
      ▼
 GPT / Claude / Llama
      │
      ▼
 Review + Summary
      │
      ▼
 GitHub PR Comment


 Technology Stack
Category	Tools
Language	Python
API	FastAPI
LLM	OpenAI GPT, Claude, Llama
Framework	LangChain, LangGraph
Version Control	Git, GitHub
Container	Docker
CI/CD	GitHub Actions, Jenkins
Deployment	AWS ECS/EKS, EC2
Monitoring	Prometheus, Grafana
Logging	Loki
Tracing	OpenTelemetry
Database	PostgreSQL
Vector DB (optional)	Pinecone, Qdrant
Secrets	AWS Secrets Manager




Project Structure
ai-code-review/

├── app/
│   ├── main.py
│   ├── github.py
│   ├── reviewer.py
│   ├── summarizer.py
│   ├── prompts.py
│   ├── config.py
│   └── utils.py
│
├── tests/
├── Dockerfile
├── requirements.txt
└── docker-compose.yml

# fast api end point
FastAPI Endpoint
from fastapi import FastAPI

app = FastAPI()

@app.post("/github/webhook")
async def webhook(payload: dict):
    return {"status": "received"}

# github pr files

from github import Github

g = Github("TOKEN")

repo = g.get_repo("owner/project")

pr = repo.get_pull(15)

files = pr.get_files()

for file in files:
    print(file.filename)

# grnerate review

from openai import OpenAI

client = OpenAI()

prompt = f"""
Review this code.

Suggest:

- Bugs
- Security Issues
- Performance
- Clean Code
"""

response = client.responses.create(
    model="gpt-4.1",
    input=prompt
)

print(response.output_text)

# pr summary prompt

Summarize this pull request.

Include

• Features added

• Bugs fixed

• Breaking changes

• Risks

• Files modified

Return markdown.

# post review to github

pr.create_issue_comment(review)

# dockerfile

FROM python:3.12

WORKDIR /app

COPY . .

RUN pip install -r requirements.txt

CMD ["uvicorn","app.main:app","--host","0.0.0.0","--port","8000"]

#github action

name: AI Review

on:
  pull_request:

jobs:
  review:
    runs-on: ubuntu-latest

    steps:

    - uses: actions/checkout@v4

    - name: Install

      run: pip install -r requirements.txt

    - name: Run

      run: python review.py

# langchain example

from langchain_openai import ChatOpenAI

llm = ChatOpenAI()

response = llm.invoke(prompt)

# optional RAG

CODING guidelines -- embedding -- pinecone -- retrieve -- gpt -- review

# deployment

github --webhook --alb --fastapi --docker --ecs --kubernetes -- openai api


# Monitoring
Prometheus (request metrics)
Grafana (dashboards)
Loki (application logs)
OpenTelemetry (distributed tracing)
CloudWatch (AWS infrastructure monitoring)


# Advanced Features

AI-generated PR summaries
Code quality scoring
Security vulnerability detection
Duplicate code detection
Unit test suggestions
Refactoring recommendations
Commit message generation
Release note generation
Slack or Microsoft Teams notifications
Jira ticket linking
Multi-model support (GPT, Claude, Llama)

# Skills Demonstrated


Python
FastAPI
REST APIs
Docker
Git & GitHub
GitHub Webhooks
GitHub Actions
Jenkins
LangChain
LangGraph
Prompt Engineering
OpenAI API
Claude API
Llama
RAG
Pinecone/Qdrant
PostgreSQL
Kubernetes
AWS (EC2, ECS, EKS, IAM)
Prometheus
Grafana
Loki
OpenTelemetry
CI/CD
DevOps
MLOps
AI Engineering

🏆 Mini Project Challenge

Build an AI Code Review Assistant:

Create a FastAPI application.
Integrate the OpenAI API (or Claude/Llama).
Use GitHub Webhooks to receive pull request events.
Generate AI-based code review comments and PR summaries using LangChain.
Store review history in PostgreSQL.
Containerize the app with Docker.
Deploy on AWS EC2 or EKS.
Automate builds using GitHub Actions or Jenkins.
Monitor the application with Prometheus, Grafana, and Loki.

Completing this project gives you hands-on experience with Python, FastAPI, LLM integration, DevOps, CI/CD, cloud deployment, and observability—all in one real-world application.
