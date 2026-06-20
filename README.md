# Phone
from ollama import chat  response = chat(     model='kimi-k2.7-code:cloud',     messages=[{'role': 'user', 'content': 'Hello!'}], ) print(response.message.content)
