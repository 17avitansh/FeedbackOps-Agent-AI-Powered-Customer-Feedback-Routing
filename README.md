# FeedbackOps-Agent-AI-Powered-Customer-Feedback-Routing
FeedbackOps Agent is an AI-driven workflow automation system built using n8n, Google Gemini, Airtable, Slack, and Gmail APIs.

The system automatically collects customer feedback through a form, classifies the feedback using an AI model, and routes it to the appropriate internal teams while maintaining a structured feedback database.

The goal of the project is to demonstrate how AI agents can automate customer feedback operations, enabling faster response times, structured feedback management, and automated team notifications.

Problem Statement

Customer feedback is often scattered across emails, forms, and support channels. Manually reviewing and routing feedback to the correct teams can be slow and inefficient.

This project solves the problem by building an AI-powered feedback triage system that:

categorizes feedback automatically

stores feedback in structured databases

routes issues to the appropriate teams

notifies stakeholders in real time

Key Features

• Automated customer feedback collection via web form
• AI-based classification of feedback into categories
• Intelligent routing to relevant teams
• Structured feedback logging in Airtable
• Real-time Slack notifications for teams
• Automated acknowledgment emails for complaints

Tech Stack

n8n – workflow orchestration

Google Gemini API – feedback classification using LLM

Airtable – structured feedback storage

Slack API – team notifications

Gmail API – automated response emails

Form Trigger – feedback input interface

Workflow Architecture

The automation pipeline follows this process:

Form Submission → AI Classification → Routing Logic → Airtable Logging → Slack Notification → Email Response

Step-by-step Flow

A user submits feedback through the n8n form trigger.

The feedback content is sent to a Gemini LLM agent.

The AI agent classifies the feedback into one of three categories:

Complaint

Compliment

Feature Request

A switch node routes the feedback based on the classification.

Feedback is stored in separate Airtable tables depending on the category.

The relevant Slack channel is notified for internal visibility.

If the feedback is a complaint, the system sends an automatic acknowledgment email to the user
