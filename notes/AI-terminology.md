# AI Engineering – Key Terms Explained

## 1. LLM (Large Language Model)

A Large Language Model is a neural network trained on massive amounts of text data to understand and generate human-like language. Examples include GPT, Claude, and LLaMA. They learn statistical patterns in language rather than explicit rules.

## 2. Tokenization

Tokenization is the process of breaking text into smaller units called *tokens* (words, subwords, or characters). Models operate on tokens, not raw text, which allows them to handle language efficiently and consistently.

## 3. Vectorization

Vectorization converts text, images, or other data into numerical vectors that models can process. In NLP, embeddings represent semantic meaning so similar concepts are close together in vector space.

## 4. Attention Process

The attention mechanism allows a model to focus on the most relevant parts of the input when generating output. It helps the model understand context, relationships, and long-range dependencies in data.

## 5. Transformer

A transformer is a neural network architecture built around self-attention instead of recurrence or convolution. It enables parallel processing and is the foundation of most modern LLMs.

## 6. Fine-tuning

Fine-tuning adapts a pre-trained model to a specific task or domain by training it further on specialized data. This improves performance while requiring far less data than training from scratch.

## 7. Few-shot Prompting

Few-shot prompting involves giving a model a small number of examples in the prompt to guide its behavior. The model learns the task pattern directly from the prompt without additional training.

## 8. Retrieval Augmented Generation (RAG)

RAG combines information retrieval with text generation. The model first retrieves relevant documents from a database and then uses them as context to produce more accurate and up-to-date responses.

## 9. VectorDB

A Vector Database stores and indexes vector embeddings for fast similarity search. It is commonly used in semantic search, recommendation systems, and RAG pipelines.

## 10. Model Context Protocol

Model Context Protocols define how contextual information (memory, tools, documents) is passed to a model. They help standardize interactions between models, agents, and external systems.

## 11. Context Engineering

Context engineering is the practice of carefully structuring prompts, retrieved data, and system instructions to maximize model performance. It is often more impactful than changing the model itself.

## 12. Agents

AI agents are systems that use LLMs to plan, reason, and take actions autonomously. They can call tools, interact with environments, and execute multi-step workflows.

## 13. Reinforcement Learning

Reinforcement Learning (RL) trains models by rewarding desirable behavior and penalizing mistakes. In LLMs, RLHF (Reinforcement Learning from Human Feedback) is used to align outputs with human preferences.

## 14. Chain of Thought

Chain of Thought refers to step-by-step reasoning that a model uses to solve complex problems. Explicit reasoning often improves accuracy on logic, math, and multi-step tasks.

## 15. Reasoning Model

A reasoning model is optimized for logical thinking, planning, and problem-solving rather than just text fluency. These models are designed to perform well on tasks requiring structured thought.

## 16. Multi-modal Models

Multi-modal models can process multiple data types such as text, images, audio, and video. They enable applications like image captioning, visual question answering, and voice assistants.

## 17. Small Language Models

Small Language Models (SLMs) are compact models optimized for efficiency and deployment on edge devices. They trade scale for speed, cost, and privacy benefits.

## 18. Distillation

Distillation transfers knowledge from a large, powerful model into a smaller model. The smaller model learns to mimic the outputs of the larger one while being cheaper to run.

## 19. Quantization

Quantization reduces model size and inference cost by lowering numerical precision (e.g., from 32-bit to 8-bit). It enables faster inference with minimal performance loss.
