# AI LinkedIn Post Automation (n8n)
An n8n workflow that drafts a LinkedIn post, waits for human approval and publishes it with an AI-generated image.

![Workflow](workflow.png)

## How it works
1. A form submission starts the workflow.
2. An AI agent (OpenRouter model) drafts the post as structured output.
3. A human approves it by Gmail.
4. Cloudflare Workers AI generates the image.
5. The post is published to LinkedIn.

## Setup
1. Import the JSON file into n8n.
2. Add your own OpenRouter, Gmail, Cloudflare and LinkedIn credentials.
3. In the image generation step, replace `YOUR_ACCOUNT_ID` with your Cloudflare account ID.
