This example shows the basics of setting up Logfire with a simple LLM prompt call — but it’s just the beginning. You can scale up and customize this setup in multiple ways depending on your goals.
## 🔄 1. Add Tracing for LLM Chains
If you're using frameworks like LangChain or semantic routers, consider wrapping each call in a logfire.span() or using Logfire’s OpenTelemetry support to auto-capture steps. This allows you to trace the full lifecycle of a user query or agent action.
## 📂 2. Integrate Logfire into a Web App
For web frameworks like FastAPI or Flask, you can inject Logfire middleware to automatically track:

Request/response cycles

Latency

Prompt calls triggered by HTTP requests

This bridges front-end requests with back-end agent behavior.
## 📉 3. Monitor Token Usage Over Time
Logfire supports token tracking out of the box with OpenAI or Anthropic SDKs. You can hook this data into:

Grafana dashboards

CSV exports for cost analysis

Alerts when usage spikes

Perfect for production-grade observability and budgeting.
## 🔐 4. Use Logfire with Secure Credentials
Never hardcode your API keys. Instead:

Store secrets in .env files

Use os.environ.get("OPENAI_API_KEY") in your code

Combine with tools like Azure Key Vault or AWS Secrets Manager in production
## 📦 5. Package It as a Reusable Agent
Once your Logfire-augmented agent is reliable:

Add __init__.py to convert to a Python package

Write tests and logging assertions

Publish to PyPI or deploy in containers using Docker