# Multi_llm-agent-
Parallel run of 10 llm using asyncio


import asyncio
import aiohttp

OLLAMA_URL = "http://localhost:11434/api/generate"
MODEL = "qwen2.5:14b"

async def generate_batch(session, batch_id):
    prompt = f"""
    Generate 30 unique test cases for Login API.
    This is batch {batch_id} of 10.
    Avoid repetition. Return JSON array only.
    """

    payload = {
        "model": MODEL,
        "prompt": prompt,
        "stream": False
    }

    async with session.post(OLLAMA_URL, json=payload) as resp:
        result = await resp.json()
        return result["response"]

async def main():
    async with aiohttp.ClientSession() as session:
        tasks = [generate_batch(session, i) for i in range(1, 11)]
        results = await asyncio.gather(*tasks)

    all_test_cases = "\n".join(results)
    print(all_test_cases)

asyncio.run(main())
