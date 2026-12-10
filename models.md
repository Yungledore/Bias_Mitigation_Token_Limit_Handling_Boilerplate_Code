# Groq models you can use (free plan, checked Dec 6, 2026)

groq.py tries the models in MODELS one by one. If one is busy or removed, it moves to the next.
To change the list, edit MODELS in groq.py, or add this line to config.py:

    GROQ_MODELS = ["openai/gpt-oss-20b", "openai/gpt-oss-120b", "qwen/qwen3.8-27b"]

| Model | What it is | Free plan limits (per account) |
|---|---|---|
| openai/gpt-oss-20b | OpenAI's open-weight model, 20 billion parameters. Fast. Thinks briefly before answering. | 30 requests/min, 1,000/day |
| openai/gpt-oss-120b | The bigger version, 120 billion parameters. Stronger answers, a little slower. | 30 requests/min, 1,000/day |
| qwen/qwen3.8-27b | Alibaba's Qwen model, 27 billion parameters (preview model). | 30 requests/min, 1,000/day |

Full, current list: https://console.groq.com/docs/models
Limits: https://console.groq.com/docs/rate-limits
