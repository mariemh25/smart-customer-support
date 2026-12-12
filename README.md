# Smart Customer Support

An AI-powered customer support email automation workflow built using n8n, OpenRouter, Gmail, and Google Docs.

## Overview

Smart Customer Support automates the handling of incoming customer emails using AI-powered classification and specialized AI agents.

The workflow identifies the type of incoming email and routes it to the appropriate processing path.

## Workflow Architecture

1. **Gmail Trigger:** Detects incoming emails.
2. **Text Classifier:** Classifies emails into three categories:
   - Customer Support
   - Complaint
   - Other
3. **Customer Support Agent:** Uses the company policy and FAQ documents to generate customer support responses.
4. **Complaint Agent:** Generates empathetic responses to customer complaints.
5. **Gmail Label:** Labels processed customer support emails.
6. **Gmail Send:** Sends customer support responses automatically.
7. **Gmail Create Draft:** Creates a draft for complaint responses, allowing human review before sending.
8. **Other:** Ignores unrelated emails.

## Technologies Used

- n8n – Workflow automation
- OpenRouter – LLM integration
- Gmail – Email processing and communication
- Google Docs – Customer support knowledge base
- AI Agents – Email response generation and processing

## Knowledge Base

The AI agents use two Google Docs as their knowledge sources:

- NexaMart Customer Support Policy
- NexaMart Frequently Asked Questions (FAQs)

These documents provide company policies, shipping information, return procedures, refund guidelines, and customer support instructions.

## Key Features

- Automated email classification.
- Specialized AI agents for customer support and complaints.
- Knowledge-based email response generation.
- Automatic replies to general customer inquiries.
- Human review of complaint responses through Gmail drafts.
- Gmail email organization using labels.

## Setup Instructions

1. Import the workflow JSON file into n8n.
2. Configure your Gmail credentials.
3. Configure your OpenRouter credentials and select a compatible chat model.
4. Connect the Customer Support Policy and FAQ Google Docs.
5. Configure the Gmail nodes.
6. Activate the workflow and test it using sample customer emails.
