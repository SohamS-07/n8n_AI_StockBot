# AI Stock Market Agent using n8n

An automated AI-powered stock analysis workflow built using n8n that retrieves market data, analyzes stock information and generates investment insights.

## Features

- Real-time stock data retrieval
- AI-powered stock analysis
- Automated workflow execution
- Company financial metric extraction
- Buy/Hold/Sell style recommendation generation
- Locally hosted n8n deployment using Docker

## Tech Stack

- n8n Workflow Automation
- Docker
- ngrok Tunneling
- Stock Market APIs
- LLM Integration
- Webhooks

## Workflow

(screenshots/workflow.png)

1. User sends stock query
2. Workflow retrieves stock market data
3. Data is processed and structured
4. AI model analyzes stock information
5. Response is generated

## Deployment

The workflow is deployed using Dockerized n8n with ngrok tunneling for external webhook access.

Deployment setup:

- n8n running inside a Docker container
- ngrok tunnel exposing the local n8n instance
- Public webhook endpoint for external access
- Persistent workflow automation environment

(screenshots/telegram-chatbot.png)

Run n8n:

```bash
docker run -it --rm \
-p 5678:5678 \
n8nio/n8n