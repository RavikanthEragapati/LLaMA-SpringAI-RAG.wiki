# Retrieval-Augmented Generation (RAG)
> [!NOTE]
> This document focuses on RAG, an important technique for AI chatbot models that help LLMs generate relevant and up-to-date content. I intentionally oversimplify the RAG system to establish a foundational understanding. In future sessions, we will explore each topic in great detail. 

__Large Language Model (LLM)__ are backbone of 🤖 AI Chatbot that can answer questions and have conversation in natural language. But just like a grad student, LLMs stop learning immediately after they graduate Training mode. 

LLMs operates in 3 fundamental modes: Training, Inference and Fine-Tuning.

1. __Training Mode:__ This is where the magic starts. The LLM is fed a massive amount of data, sometimes petabytes, across billions of parameters. This process requires vast computing power, high-quality data, and significant time and engineering effort. It's how the model learns grammar, context, and general world knowledge.

2. __Inference Mode:__ Once LLM graduates training mode, the model is "switched on" for real-world use. It’s now ready to answer questions, write code, or draft emails. Crucially, it stops learning. The model's knowledge is frozen in time, the moment its training ended.

3. __Fine-Tuning Mode:__ This is the process of taking a pre-trained LLM (like LLaMA) and further training it on a smaller, highly focused dataset. This process doesn't teach the foundational model brand-new concepts; instead, it refines its behavior, style, and tone. 

But retraining a LLM is expensive and requires significant time, compute, and expert data engineers. There are methods such as LoRA (Low-Rank Adaptation) where we inject small trainable adapters into the model and only train the adapter reducing the cost compared to fine-tuning a full LLM but its still significantly expensive to continuously training adapters and keeping LLM up-to-date with forever-changing world.


__Challenge:__ How do we make an LLM smart about specific details without constantly retraining it?<br>
__Answer:__ Retrieval-Augmented Generation (RAG), We simply store all the specific knowledge in a database. When an user asks a question, we retrieve relevant data from DB, we augment this knowledge to the original question and ask the LLM to do the thing it does best which is to generate text based on the question and the knowledge. 

Basically we are slipping a cheat slip to LLM.<br>
<img width="40%" height="40%" alt="image" src="https://github.com/user-attachments/assets/db2c5790-7984-4efc-ac2c-390018bd5594" />


## Topics
1. [Chunking](https://github.com/RavikanthEragapati/LLaMA-SpringAI-RAG/wiki/1.-Chunking)
2. [Embedding](https://github.com/RavikanthEragapati/LLaMA-SpringAI-RAG/wiki/2.-Embedding)
3. [Vector Database](https://github.com/RavikanthEragapati/LLaMA-SpringAI-RAG/wiki/3.-Vector-Database)
4. [Chat Memory](https://github.com/RavikanthEragapati/LLaMA-SpringAI-RAG/wiki/4.-Chat-Memory)
5. [Prompt Engineering](https://github.com/RavikanthEragapati/LLaMA-SpringAI-RAG/wiki/5.-Prompt-Engineering)
6. [System Design](https://github.com/RavikanthEragapati/LLaMA-SpringAI-RAG/wiki/6.-System-Design)
7. [Whats Next!!](https://github.com/RavikanthEragapati/LLaMA-SpringAI-RAG/wiki/7.-Whats-Next!!)

__AI Chatbot Demo:__

https://github.com/RavikanthEragapati/LLaMA-SpringAI-RAG

https://github.com/RavikanthEragapati/read-chunk-embed-load

https://github.com/RavikanthEragapati/embed-service-py


