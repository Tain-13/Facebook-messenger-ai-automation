# Facebook Messenger AI Automation

An AI-powered Facebook Messenger automation workflow built using n8n, Google Gemini AI, and Pinecone Vector Database.

## Features

- Automated Facebook Messenger responses
- AI-powered message processing
- Image analysis
- Automatic image summarization
- Knowledge base integration with Pinecone
- AI-powered question answering
- Webhook-based message handling

## Tech Stack

- n8n
- Google Gemini AI
- Pinecone Vector Database
- Facebook Messenger API
- HTTP Request
- Webhooks

## Workflow Architecture

1. Receive incoming messages through Facebook Messenger Webhook.
2. Route incoming messages using the Switch node.
3. Process text messages using an AI Agent.
4. Analyze images using an image analysis node.
5. Generate short image summaries.
6. Retrieve relevant information using Pinecone.
7. Process questions using an AI Agent.
8. Send responses through the Facebook Messenger API.

## Installation

1. Import the workflow JSON file into n8n.
2. Configure Facebook Messenger credentials.
3. Configure Google Gemini API credentials.
4. Configure Pinecone credentials and index.
5. Set up the Facebook Webhook.
6. Test the workflow.

## Security

Never share API keys, access tokens, app secrets, or private credentials.

## Author

Jinnatul Islam Tain
