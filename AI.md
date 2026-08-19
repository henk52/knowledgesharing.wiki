# AI


- [DevOps AI Toolkit](https://devopstoolkit.ai/)
- [](https://github.com/gpt-engineer-org/gpt-engineer/tree/main)
- [](https://github.com/OpenBMB/ChatDev)
- [LM studio](https://lmstudio.ai/)
- [Ollama](https://ollama.com/)
- [Hugging face](https://huggingface.co/)

- [](https://mistral.ai/news/announcing-mistral-7b/)

- [Training Your Own AI Model Is Not As Hard As You (Probably) Think](https://www.youtube.com/watch?v=fCUkvL0mbxI)
- [Building a Research Multi Agent System](https://github.com/GoogleCloudPlatform/generative-ai/blob/main/gemini/agents/research-multi-agents/intro_research_multi_agents_gemini_2_0.ipynb)

- [ZTA: Zero Token Architecture - Kelsey Hightower | PlatformCon 2026](https://www.youtube.com/watch?v=A7WFt2JQ5sg) - using zero ai tokens once you have the concept.

## Introduction

### Vocabulary

- ABI - Always Be Iterating
- Agent - programs where LLM outputs control the workflow. [](https://www.udemy.com/course/the-complete-agentic-ai-engineering-course/learn/lecture/49770897#overview)
- Agentic workflow - happens within the same session? where the llm switches between roles?
  - deterministic outcomes
  - well defined taks
- Agentic frameworks
  - Not framworkd
    - No framework - no abstractions, you connect to LLMs directly.
    - MCP - Model Context Protocol.
      - Not a framework, it is a protocol.
      - Three components
        - Host - is an LLM app like Claude or our Agent architecture.
        - MCP Client - lives inside the host and connects 1:1 to the MCP server.
        - MCP server - provides tools, context and prompts.
  - Midlayer
    - OpeAI Agents SDK -
    - CrewAI - For multi agent systems, handled through configurations.
  - Top layer
    - Langraph -
    - AutoGen -
- AGI eval
- AI Agent - is like an expert designed to help with taks and answer questions.
  - Autonomous problem solving
  - Complex task automation
  - Unpredicable environments.
- BBH
- Chain of thought prompting - ask the AI to explain its reasoning as a step by step process.
  - through out the prompting sequens tag on the prompt: explain your though process.
- Code
- Coder agent - seems to be an agent that uses code(python) to come up with the answer.
- Comprehension
- Fine-tuning - a process of retraining a base, foundational model on new data.
- GGUF - a file format or storing models for inference with GGML.
- Knowledge
- LLM - Large Language Model
- Math
- MCP - Model Context Protocol. For connecting an AI agent to any API you configure the MCP to.
- Meta prompting - use AI to help you come up with a prompt.
- ML - Machine Learning
- MMLU
- Modality
  - Pretrained -
  - Finetuned -
- MoE - Mixture-of-Experts.
- MT-Bench -
- Multimodal prompting
  - Audio
  - Code
  - Pictures
  - Video
- Parameters - the number of learnable and adjustable parameters that the model contains.
  - Parameters are the internal variables that the model adjusts during the training process to learn patterns and relationships in the data.
  - In the context of neural networks, which are the architecture underlying LLMs, parameters include weights and biases.
- Prompt chaining - guides generative ai tool through a series of interconnected prompts, adding new layers of complexity along the way.
- [QLearning](https://youtu.be/2H3MS-bi2FE?si=oiwOCfg-byWjlU5_&t=463) - temporal difference learning
  - Q\* - the optimal Q, when you are able to sample from all possible outcomes for ever over time
- PRD - Product Requirements Document
- Quantized - refers to the process of reducing the precision of numerical representations. It involves representing numerical values with fewer bits, typically by converting them to a lower bit-width format, such as using 8-bit integers instead of 32-bit floating-point numbers.
  - to make models more efficient in terms of memory usage and computation.
- RAG - Retriaval Augmented Generation[What is Agentic RAG?](https://www.youtube.com/watch?v=0z9_MhcYvcY).
- Reasoning
- Tree-of-thought prompting - forcing the llm to concidere the subject from different perspectives via agents.
  - e.g
    - for developing novel plots with new characters
    - creating outline for drafting sections in lengthy documents

### Models

- Mistral 7B
- Bloom

#### Comparison points

- MMLU
- Knowledge
- Reasoning
- Comprehension
- AGI eval
- Math
- BBH
- Code

### Challenges with AI

- Hallucination - invent things that doesn't exist or lie.
- Biases -

### Workflow overview

#### Prompt chaining

building effective agents

```mermaid
graph LR;
  in((in))-->llm1;
  llm1-->gate(gate)
  gate-->llm2;
  llm2-->llm3;
  llm3-->out((out));
```

- angular box - LLM
- round corner box - gate - code

#### Routing

Direct an input into a specialized sub-task, ensuring separation of concerns.

```mermaid
graph LR;
  in((in))-->router[LLM Router];
  router-->llm1;
  router-->llm2;
  router-->llm3;
  llm1-->out((out));
  llm2-->out;
  llm3-->out((out));
```

- router - triage and route to the most fit llm.
  - e.g. medical diagnostics.

#### Parallelization

Breaking down tasks and running multiple subtasks concurrently.

```mermaid
graph LR;
  in((in))-->router(coordinator);
  router-->llm1;
  router-->llm2;
  router-->llm3;
  llm1-->aggregator(Aggregator);
  llm2-->aggregator;
  llm3-->aggregator;
  aggregator-->out((out));
```

- coordinator - .
- aggregator - e.g. llm1-3 generates different parts of a report and the aggregator puts them all together.
  - or all LLMs can do the same tasks and aggregator then creates the "mean"

#### Orchestrator-worker

Complex tasks are broken down dynamically and combined

```mermaid
graph LR;
  in((in))-->router[Orchestrator];
  router-->llm1;
  router-->llm2;
  router-->llm3;
  llm1-->aggregator[Synthesizer];
  llm2-->aggregator;
  llm3-->aggregator;
  aggregator-->out((out));
```

- Orchestrator - .
- Synthesizer - e.g. llm1-3 generates different parts of a report and the aggregator puts them all together.
  - or all LLMs can do the same tasks and aggregator then creates the "mean"

#### Evaluator-optimizer

LLM output is validated by another

```mermaid
graph LR;
  in((in))-->generator;
  generator -->|solution|evaluator;
  evaluator -->|reject w feedback|generator;
  evaluator-->|accepted|out((out));
```

e.g. code generator/security evaluator.

#### By contrast, agents

- Open-ended
- feedback loops
- No fixed path

```mermaid
graph LR;
  in([human])-->llm[LLM call];
  llm -->|Action|environment([environment]);
  environment-->|feedback|llm;
  llm-->stop(stop);
```

### Agents

#### Defining agents(it's ambiguous)

[Agentic AI Engineering: Complete 4-Hour Workshop feat. MCP, CrewAI and OpenAI Agents SDK](https://www.youtube.com/watch?v=LSk5KaEGVk4)

- AI Agents are programs where LLM outpus control the workflow.
  - In practice, describes an AI solution that involves any or all of these:
    - Multiple LLM calls
    - LLMs with ability to use tools
    - An environment where LLMs interact
    - A planner to coordinate activities
    - Autonomy

- Workflows - systems where LLMs and tools are orchestrated through predefined code paths.
- Agents - Systems where LLMs dynamically direct their own processes and tool usage, maintaining control over how they accomplish tasks.
- Tools - give LLMs autonomy
  - give an LLM the power to carry out actions like query a database or message other LLMs
- Risks of agent systems
  - Unpredictable path
  - Unpredictable output
  - Unpredictable costs
  - Addressing risks
    - Monitor
    - Guardrails ensure your agents behave safely, consistenly, and within you intended boundaries.

### Prompting

#### Google prompt engineering

- [Google's 9 Hour AI Prompt Engineering Course In 20 Minutes](https://www.youtube.com/watch?v=p09yRj47kNM)

- Persona -
  - e.g. act as an anime expert
- Task - what you want the AI to do.
  - e.g. suggest an anime gift for my friend's birthday
- output?
  - e.g organize that data as a table
- Context
  - e.g. turning 29 years old and their top anime characters are xxx
- Referenes - provide examples to the AI
  - e.g. past presents the person has enjoyed.
- Constraints -
- Evaluate - you evaluate the output, to decide if you like it or not.
- Iterate - refine the prompt
  - Iteration methods
    - revisit the prompting framework.
    - separate your prompts into shorter sentences.
      - task1, task2, task3 etc.
      - e.g: Summarize the key data points and information in this report. Then create visual graphs from the data and shorten the key information into bullets.
        - summarize the key data points and information in this report.
        - create visual graphs with the data you summarized
        - Shorten the key information you summarized into bullets.
    - ask it to tell it like a story ???
    - Introduce constraints
      - e.g. for Generate a playlist for a road trip
        - only use brazilian music style
        - only use chilled and adventures tempo
        - only songs about heart break

Example

- I'm a gym manager and we have a new gym schedule. Write an email informing our staff of the nes schedule. Highlight the fact that the M/W/F Cardio Blast class changed from 7:00am to 6:00am. Make the email professional and friendly, and short so that the readers can skim it quickly
  - Persona: I'm a gym manager
  - Context: we have a new gym schedule.
  - Task: Write an email informing our staff of the nes schedule. Highlight the fact that the M/W/F Cardio Blast class changed from 7:00am to 6:00am.
  - Output: Make the email professional and friendly, and short so that the readers can skim it quickly
- Attached is a google sheet of store data. How can I create a new column in sheets that calculates the average sales per customer for each store.
  - context: Attached is a google sheet of store data.
  - task: How can I create a new column in sheets that calculates the average sales per customer for each store.

- prompt chaining
  - Generate three options for a one-sentece summary of this novel manuscript. The summary should be similar in voice and tone to the manuscript but more catchy and engaging.
    - Taks: Generate three options for a one-sentece summary of this novel manuscript.
    - Output: The summary should be similar in voice and tone to the manuscript but more catchy and engaging.
  - Create a tagline that is a combination of the previous three options, with a special focus on the exciting plot twist and mystery of the book. Find the catchiest and most impactful combination. The tagline should be concise and leave the reader hooked and wanting to read more.
    - Task: Create a tagline that is a combination of the previous three options
    - Context: with a special focus on the exciting plot twist and mystery of the book
    - Output: Find the catchiest and most impactful combination. The tagline should be concise and leave the reader hooked and wanting to read more.
  - Generate a six-week promotional plan for a book tour, including what locations I should visit and what channels I should utilize to promote each stop on the tour.

- Tree-of-thought prompting
  - imagine three different designers are pitching their design to me. All designers will write down one step of their thining, then share it with the group. Then all experts will go on to the next step, etc. If any expert realizes they're wront at any point they will leave. The question is: Generate an image that is visually energetic, and getures images of art supplies and computers. Show me three suggestions in very different styles from simple to detailed and complex.
    - prompt after looking at the generated images:
      - I like the first one, and I would like to expand the idea a little bit more and perhaps generate three different color schemes for that concept.

- You can combine tree of thought and chain of thought by asking the ai to explain its reasoning at each itteration, so you can provide feedback.

- write a casual summary
  - write a a summary in a friendly, easy to understand tone like explaining to a curious friend
  - you can also reference other e-mails that you have written in the past and tell the AI to match the tone

#### ChatGPT prompt formula

- [Master the Perfect ChatGPT Prompt Formula (in just 8 minutes)!](https://www.youtube.com/watch?v=jC4v5AS4RIM)

- task (mandatory) -
  - Always start the task sentence with an action verb,
    - Generate
    - Give
    - Write
    - Analyze
    - etc.
  - Include what the endgoal is
    - simple task
    - multi-taks
- context (important) -
  - you need to limit the endless possibilities for context
  - what is the subjects background
  - what does success look like
  - what environment are they in
- exemplar (important) - including a relevant example will greatly improve the quality of your output
- persona (nice to have) - who you want chatgpt to be
  - think of someone you wish you had instant access to witht eh task you're facing
  - you are an experienced physical therapist with over 20 years of
- format (nice to have) - visualize the exact format you want the end result to be in
  - e.g.
    - output in table format with coumn headers: feedback, team and priority
    - e-mails
    - bullet points
    - code blocks
    - paragraphs
    - markdown
- tone (nice to have) -
  - use a casual tone of voice
  - use a formal tone of voice
  - give me a witty output
  - show enthusiasm
  - sound pessimistic

- e.g.
  - context task
    - I'm a 70kg make, give me a 3-month training program

- examples
  - proofread this email below and correct all typos and grammar mistakes. Bold all changes you make: xxx

#### AI Agent prompting

- Act as a career development training simulator. Your task is to help interns master interview skills and conduct converstaions with potential managers. You need to support the following types of conversations: Articulating strenght and skills. Communicating professionally and confidently. Discussing future career development goals. Once an intern has picked a conversation topic, provide details abou the situation and the iterviewers role. Then act as the inverviewer and allow the intern to participate as the employee. Make sure to guide the conversation in a way that will allow the intern to exercise their interview skills. Continue the role play until the intern replies with "JAZZ HANDS" After the inter give s the stop rule "JAZZ HANDS" provides them with key takeaways for the simulation and skulls they can work on.

- Always ask it to explain its reasoning, this will give better outcomes [Agentic AI Engineering: Complete 4-Hour Workshop feat. MCP, CrewAI and OpenAI Agents SDK](https://youtu.be/LSk5KaEGVk4?si=kVC-VuIFgwu-tuHG&t=2726)
  - it is more likely to output tokens consistent with its reasoning, if you have asked for the reasoning. (local bias)

## Model selection


- Use Sonnet 4.6 as your primary model for drafting, structuring, and iterating on Product Requirements Documents (PRDs). Reserve Opus 4.6 strictly for the final review pass on highly complex, cross-functional specs.


## Product development with LLM

please update PRD.md to allign with the documentation directives

### PRD vs SyRs preference for LLMs

(from the claude opus 4.8)

an LLM tends to lean on a PRD more readily than a SyRS because a PRD plays to what the model is good at, while a SyRS plays to what it's weak at.
Why the PRD is easier for the model

It's written in rich natural language with intent and rationale ("we want X because users struggle with Y"). LLMs are trained overwhelmingly on that kind of narrative prose and reason well over goals and context.
It's tolerant of inference. Gaps can be filled from surrounding context, which is exactly what an LLM does by default.
There's far more PRD-shaped material in training data (product blogs, user stories, feature docs) than formal requirements specs.

Why the SyRS is harder

It's terse, atomic "shall" statements stripped of the "why." Less context means less for the model to reason from.
It assumes a discipline the model doesn't naturally honor: traceability, unique IDs, verifiability, no ambiguity, one requirement per line. An LLM will happily paraphrase or merge these, which quietly breaks that discipline.
Correctness is conformance, not elaboration. The SyRS wants precise adherence, whereas the model's instinct is to generate and expand — the opposite of what a spec rewards.

So the "keenness" is really the model gravitating toward the document that matches its strengths (narrative reasoning, gap-filling) over the one that demands formal precision and constraint-checking.

#### LLMs take on the differences between PRD and SyRs

The difference between a PRD (Product Requirements Document) and a SyRs (System Requirements Specification) comes down to a shift in perspective: one focuses on the user and business, while the other focuses on the technology and architecture.

Think of it as a baton pass in the product development relay race: the PRD captures the user's problem, and the SyRs translates that problem into exact engineering reality.

The House Analogy
The PRD is the architect's floor plan and client wish list: "We need a three-bedroom house with an open-concept kitchen, lots of natural light, and a master bathroom that feels like a spa." It describes the experience and the value.

The SyRs is the structural engineer’s blueprint: "The main support beam must handle 5,000 lbs of load, the water lines must use two-inch copper piping, and the electrical panel requires 200-amp service." It describes the technical parameters required to make the house stand up.

Key Differences at a Glance

| Feature        | PRD 	                          | SyRs (System Requirements Specification) |
| Primary Focus	 | The User & The Business	      | The System & The Software |
| Core Question	 | What are we building, and why?	| How will the system technically perform it? |
| Primary Author | Product Manager (PM)         	| Systems Engineer, Enterprise Architect, or Technical BA |
| Main Audience	 | Design, Marketing, Execs, and Engineering Leads	| Developers, QA Engineers, and DevOps |
| Key Content	   | User personas, user stories, success metrics, wireframes.	| System architecture, API contracts, data models, hardware constraints. |

- The PRD: Defining the Problem Space
  - The PRD is a living document used to align the entire cross-functional team on what a new product or feature should achieve. It ignores the underlying code and focuses heavily on the value proposition.
  - A standard PRD includes:
    - Objectives and Goals: Why are we building this feature? 
      - What business metrics (e.g., user retention, revenue) will it drive?
    - User Personas and Stories: 
      - "As a frequent traveler, I want to save my passport details securely so I can check out in under 30 seconds."
    - Scope & Release Criteria: What features are absolute must-haves for the Minimum Viable Product (MVP), and what can wait for V2?
    - User Experience (UX) Flow: High-level wireframes or user journeys showing how a customer navigates the feature.
    - Crucial Detail: A good PRD deliberately leaves the technical implementation open.
      - It tells the engineering team what problem needs solving, giving them the creative freedom to architect the best solution.
- The SyRs: Defining the Solution Space
  - Once the PRD is approved, the engineering team or systems engineers take those requirements and map them out into a SyRs. This document is highly technical, strict, and precise.
  - A standard SyRs includes:
    - Functional Requirements: Granular breakdowns of system behavior
      - (e.g., "When the user clicks 'Save,' the system must encrypt the payload using AES-256 and return a 201 Created status code within 200 milliseconds.")
    - Non-Functional Requirements (NFRs): System qualities like scalability, security, and performance limits 
      - (e.g., the platform must handle 10,000 concurrent requests or maintain 99.9% uptime).
    - System Architecture & Data Flows: Block diagrams showing how servers, databases, and third-party APIs interact.
    - Assumptions & Constraints: Legacy systems that must be integrated, specific programming language limitations, or regulatory compliances (like GDPR or HIPAA) that the code must satisfy.





## Tools

### LM Studio

### Ollama

- [Importing Open Source Models to Ollama](https://www.youtube.com/watch?v=fnvZJU5Fj3Q)
- [Ollama](https://ollama.com/)
- [running ollama with Radeon GPU](https://blog.rabu.me/ollama-running-on-an-amd-gpu/)
- [How to install the Radeon drivers on linux](https://rocm.docs.amd.com/_/downloads/install-on-linux/en/develop/pdf/)
- [](https://cheatsheet.md/llm-leaderboard/ollama)
- [](https://github.com/ollama/ollama/blob/main/docs/tutorials/langchainpy.md)
- [](https://thoughtbot.com/blog/how-to-use-open-source-LLM-model-locally)
- [](https://thenewstack.io/how-to-set-up-and-run-a-local-llm-with-ollama-and-llama-2/)
- [OLLAMA: How to Run Local Language Models Like a Pro](https://cheatsheet.md/llm-leaderboard/ollama)
- [Run ollama with an AMD GPU on Arch](https://blog.rabu.me/ollama-running-on-an-amd-gpu/)

#### Installing Ollama

- OLLAMA_HOST=0.0.0.0:11434 ollama serve

### Claude

- [How to Structure .Claude/ Folder for Maximum Efficiency](https://levelup.gitconnected.com/how-to-structure-claude-folder-for-maximum-efficiency-c26ef3f552ba)

## Agentic frameworks

### CrewAI core concepts

- Agent: an autonomous unit, wih
  - an LLM
  - a role
  - a goal
  - a backstory
  - memory
  - tools
- Task: a specific assignment to be carried out, with
  - a description
  - expected output
  - agent
- crew: a team of agents and tasks; either:
  - Sequentail: run tasks in order they are defined
  - Hierarchical: use a manager LLM to assign

Lightweight, but somewhat more opinionated than OpenAI agents SDK - more terminology, more prescriptive.

#### Five steps to a crew AI project

- Create the project
  - `crewai create crew my_project`
- Fill in the confi yaml files to define the Agents and Tasks
  - agents.yaml
  - tasks.yaml
  - there are other ways but this is the easiest.
- complete the crew.py module to create the Agents, Takss and Crew, referencing the config.
  - stiches together your crew.
- update main.py to set any inputs.
- run with: `crewai run`

## fine tuning

- [What If Your LLM Could Become an Expert on Anything You Want?](https://www.youtube.com/watch?v=mQBgMA1B840)
- [Top 5 LLM Fine-Tuning Use Cases you need to know](https://www.youtube.com/watch?v=v1R8uPqjNAU)

- not adding new data
- restructuring its existing knowledge
- how to behave in specific manner
- advantages
  - improved UX
  - higher quality output
  - less hallucinations
  - shorter prompts
  - excellent accuracy
- fine tune on
  - ?
  - custom tone, to be used as a company support ai, to give brand consistency.
  - language translation -
  - data extraction -
- tools for finetuning
  - CodeAlpaca-20k
  - [Evol-Instruct-Code-80k-v1](https://github.com/nickrosh/evol-teacher)
  - codeparrot/github-code
- terms/concepts
  - [Transformers](https://www.youtube.com/watch?v=_UVfwBqcnbM) - Transformers provides APIs and tools to easily download and train state-of-the-art pretrained models
  - Datasets- Datasets is a library for easily accessing and sharing datasets for Audio, Computer Vision, and Natural Language Processing (NLP) tasks
  - PEFT - Parameter-Efficient Fine-Tuning
    - methods enable efficient adaptation of pre-trained language models (PLMs) to various downstream applications without fine-tuning all the model's parameters
  - trl - Transformer Reinforcement Learning
    - a set of tools to train transformer language models. In this case the Supervised Fine-tuning step (SFT)
  - QLora
  - Quantized model
  - SFT - Supervised Fine-tuning step

- You need a database for fine-tuning
  - google?
  - kaggel
  - create your own
- follow instructions on [Fine_tuned_Llama_PEFT_QLora.ipynb](https://colab.research.google.com/drive/1Ud2vVdjxs18qPCXG334E5rZfvo9b3nUN?usp=sharing)

- fine tuning with [Fine Tune LLaMA 2 In FIVE MINUTES! - "Perform 10x Better For My Use Case"](https://www.youtube.com/watch?v=74NSDMvYZ9Y)
  - [gradient](https://grdt.ai/mberman)

## CLI agents

### Claude cli agent

#### Installing Claude cli agent

- `curl -fsSL https://claude.ai/install.sh | bash`
  - [Terminal](https://claude.ai/code/family)
- `echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.config/zsh/.zshrc && source ~/.config/zsh/.zshrc`
- `claude --help`
- [Claude Code overview](https://code.claude.com/docs/en/overview)

#### Configure the claude cli agent

- TODO Allow it to send slack messages
- TODO allow it to use kubectl
- TODO allow it to use confluence
- TODO allow it to search jira
- TODO allow it to search gitlab
- TODO allow it to search AWS documentation

## Scratchpad

### TODO

look at

- WizardCoder-python-34b
- huggingfaceh4/open_llm_leaderboard

### LLM vs ML

"LLM" (large language model) and "ML" (machine learning) are related concepts within the broader field of artificial intelligence.

In summary, LLMs are a specific application of machine learning, focusing on language-related tasks. The development and success of large language models have been driven by advancements in machine learning techniques, particularly in the realm of deep learning and neural networks.

#### Large Language Model (LLM)

LLM refers to a type of machine learning model, specifically designed for natural language processing tasks. Examples of large language models include GPT-3 (Generative Pre-trained Transformer 3) and similar architectures. LLMs are trained on massive amounts of text data to understand and generate human-like language. They are used in various natural language understanding and generation tasks, such as language translation, text completion, and question answering.

#### Machine Learning (ML)

Machine learning is a broader concept that encompasses various algorithms and techniques designed to enable computers to learn from data. It involves developing models that can recognize patterns, make predictions, or perform tasks without being explicitly programmed for those tasks. Machine learning can be categorized into different types, including supervised learning, unsupervised learning, and reinforcement learning.

### Math behind LLM

The math behind Large Language Models (LLMs) involves the use of neural network architectures, particularly deep learning techniques. LLMs, such as GPT (Generative Pre-trained Transformer) models, are built upon transformer architectures. Here are key mathematical concepts involved:

- Linear Algebra:
  - Matrices and Vectors: LLMs process input data, such as sequences of words or tokens, using matrices and vectors. The weights connecting the neurons in the neural network are represented by matrices.
  - Matrix Multiplication: The core operation in neural networks is matrix multiplication. It is used to transform input vectors through the layers of the network.
- Calculus:
  - Derivatives: Training a neural network involves minimizing a cost function. Calculus, specifically derivatives, is used to find the gradient of the cost function with respect to the model parameters. This gradient is used in optimization algorithms like stochastic gradient descent to update the model parameters during training.
- Probability and Statistics:
  - Softmax Activation: The softmax function is often used in the output layer of a language model to convert the raw model outputs into probabilities. This is crucial for generating coherent and meaningful sequences of words.
  - Cross-Entropy Loss: Cross-entropy is a common loss function used in language models. It measures the difference between the predicted probability distribution (model output) and the true distribution (ground truth).
- Attention Mechanism:
  - Attention Weights: Transformers, the architecture underlying many LLMs, use attention mechanisms. Attention involves assigning weights to different parts of the input sequence when processing a particular token. The attention weights are computed using softmax and are influenced by the similarity between tokens.
- Optimization Algorithms:
  - Stochastic Gradient Descent (SGD) and Variants: These algorithms are used to update the model parameters during training. They involve adjusting weights in the direction that minimizes the loss function.
- Activation Functions:
  - ReLU (Rectified Linear Unit), Sigmoid, Tanh: These are activation functions that introduce non-linearity into the model, enabling it to learn complex patterns.

In summary, the math behind LLMs involves a combination of linear algebra, calculus, probability, and statistics, with specific attention to neural network architectures and optimization algorithms. The use of deep learning techniques allows these models to capture intricate patterns and relationships in large amounts of language data.

### Further training

Further training a Large Language Model (LLM) involves fine-tuning or continuing the pre-training process on specific datasets or tasks. The process may vary depending on the architecture of the LLM, but here are general steps for fine-tuning:

- Data Preparation:
  - Assemble a dataset that is relevant to the specific task you want the LLM to perform better on. This could be a domain-specific corpus or a dataset tailored to a particular language task.
- Model Selection:
  - Choose the pre-trained LLM that best aligns with your task. For example, GPT models pre-trained on a diverse range of data can be fine-tuned for various tasks.
- Fine-tuning Architecture:
  - Modify the architecture if necessary. Some LLMs come with specific fine-tuning mechanisms, allowing you to adjust hyperparameters or add task-specific layers.
- Loss Function:
  - Define a task-specific loss function. This guides the model towards optimal performance for the specific task you're focusing on.
- Optimization:
  - Use an optimization algorithm, such as stochastic gradient descent (SGD) or its variants, to minimize the defined loss function. Adjust learning rates and other hyperparameters based on the specifics of your task.
- Training:
  - Train the model on your task-specific dataset. Depending on the scale of the fine-tuning task, you may need fewer training steps compared to the initial pre-training.
- Validation and Evaluation:
  - Monitor the model's performance on a validation set throughout training. Evaluate its performance on a separate test set to ensure generalization to new data.
- Iterative Process:
  - Fine-tuning is often an iterative process. You may need to experiment with different hyperparameters, adjust the dataset, or fine-tune for different durations to achieve the desired performance.

It's crucial to note that fine-tuning should be done responsibly, considering ethical implications and potential biases in the data. Also, be aware of potential overfitting to the specific fine-tuning dataset, which might affect the model's generalization to new, unseen data.

Specific tools and libraries like Hugging Face's Transformers or TensorFlow's Keras API often provide convenient interfaces for fine-tuning popular LLMs. Always refer to the documentation provided by the model's developers for guidelines specific to the model you are using.

## vibe coding

- [Build Better Apps with AI Using This One Simple Document (PRD Guide)](https://www.youtube.com/watch?v=MZjW7mlRgdw)

### Vibe coding steps overview

- Prompt for prd
- review the prd document
- TODO Look into requirements
- Step 2: Define the repository layout
- Step 3: Define service contracts (lightweight)
- Step 4: Define the observability baseline
- Step 5: Generate the skeleton, not the full system
  - Builds
  - Runs
  - Emits telemetry
  - Does not yet do “real work”
  - Each service should:
    - start
    - connect to NATS
    - expose one endpoint or subscription
    - emit at least one trace + metric
- Step 6: Iterate service by service
  - Only after the skeleton is solid:
    - add DB simulation
    - add aggregation
    - add failure injection
    - add richer spans/logs

#### prompts for investigations

- also gives it background
- come up with a plan
- come up with a plan on how to investigate this
- go through the summary and produce citation style references
- go through the final symmary for every reference if the there is no concrete references remove it


#### Prompts for coding

- make a plan
- if you are uncertain then ask questions
- tell it to break down to as small tasks as possible and run them in parralllel.
- review the changes would you do anything differently?
- tell it where the script is, where it gets the information from and where it puts the information.

- use opus 4.6 (knows what effort it needs to run on)

#### make a capability document.

- ask what can you do right now

### AI prompts

### PRD prompt

What the PRD prompt consists of

- Please help create a Product Requirement Document.
- What is being built
- The tech stack
- Features
- Ask if there is anything that needs to be clarified

For implementation do: build the app as specified in the prd_rust_based_microservice_api_simulator.md

#### First attempt

Please help create a Product Requirement Document.
Here is what is to be built: A set of rust binaries that can be used to simulat a microservice api application.

The tech stack to use is:

- rust for programming
- each rust binary to run in a separate container
- use opentelemtry for telemetry.
- use the opentelemetry collector for receiving the telemetry
- use nats for message exchange.
- at the very least provide:
  - api micro service
  - message router micro service
  - simulated database micro service
  - any other simulated micro service?

Ask if there is anything that needs to be clarified

### Working with copilot

Start with `/init` in the chat prompt when the project has been started


There are two natural homes:

README.md — project background, purpose, high-level description, and user-facing context. This is where humans (and agents) look first to understand what the project is and why it exists.

copilot-instructions.md — agent-focused: how to work in the codebase. Keep this focused on actionable guidance (build commands, architecture, conventions), not on product requirements.

For detailed requirements specifically, two common approaches:

A docs/ directory (e.g. docs/requirements.md, docs/architecture.md) — good for structured, growing documentation
A top-level REQUIREMENTS.md or SPEC.md — simpler, fine for early-stage projects

Given that this is an early scaffold, I'd suggest adding a Background and Planned Features section to README.md now, and creating docs/ once requirements become detailed enough to warrant it. Would you like me to draft that README section?

#### Prep for prd doc - prompt

- Please look at the available files in this project. What information needs to be added where to prepare to create a  production document
  - address important findings.
- Please help create a Product Requirement Document. Please scan the project for information. Ask if there is anything that needs to be clarified

## Prompting

## agentic systems

[](https://medium.com/data-science-collective/a-step-by-step-guide-for-developing-your-personal-agentic-system-24c6cd6fa849)

- when we try to use language models for complex tasks, they require multiple forms of reasoning simultaneously. What we want in a single prompt is:
  - Retrieve information,
  - Reason over documents,
  - Validate structure,
  - Provide feedback,
  - Maintain consistency,
  - generate a coherent final response.

Trying to solve everything in one large prompt becomes messy and unreliable. This is exactly where AI agents enter the stage. Instead of asking one massive model to solve an entire problem at once, agentic systems decompose the task into smaller, specialized subtasks. Multiple agents can then work together toward a shared objective, where each agent focuses on a specific responsibility.


- Prompt Instability:
  - Single-pass architectures are highly sensitive to minor structural variances. Small changes in wording can significantly alter the output scores and feedback quality, even when evaluating the same underlying document.
- Lack of Structure:
  - A single prompt produces a single output. No checkpoints. No reasoning steps. This makes the system incredibly difficult to debug, validate, or audit. If the final answer is incorrect, there is no clear way to trace where the reasoning chain fractured.
- The solution?
  - Create a large modular system out of simpler parts by using Small Local Language Models for Specialized Tasks.
- when you use one large language model, you call it a model, but when you use multiple LLM models in a joint goal, you can talk about an agentic system.

most common agents:

- A1: Retrieval agent: To identify relevant sections of a document.
- A2: Reasoning agent: To analyze the retrieved context.
- A3: Summary agent: To summarize the retrieved context.
- A4: Evaluation agent: To validate completeness or quality.
- A5: Scoring agent: To assign confidence or ranking.
- A6: Orchestration agent: To aggregate the final response and determine whether the task is done or needs another round of thinking.


### RAG

Retrieval-Augmented Generation (RAG) fixes this problem by introducing an external retrieval layer before generation. Instead of sending the full document to the model, the system first searches for the most relevant text fragments and only provides those fragments as contextual input to the LLM.

Imagine your brain was split into thousands of tiny, searchable memory fragments. When you ask yourself, “Where are my keys?”, you do not replay your entire life story. Instead, you subconsciously retrieve only the memories that seem relevant: arriving home, putting something on the kitchen table, grabbing your jacket, and so on. RAG works similarly.

If an important chunk is not retrieved, the model may fill the missing gap with a plausible-sounding answer rather than the correct one. In other words, the generation quality is fundamentally constrained by the retrieval pipeline. 

In many modern agentic systems, RAG acts as the external memory layer of the architecture. The context window becomes temporary working memory, while the vector database functions as persistent semantic storage.

- In many modern agentic systems, RAG acts as the external memory layer of the architecture. 
  - The context window becomes temporary working memory, while the vector database functions as persistent semantic storage.
  - Together, they form one of the foundational building blocks of practical LLM Operating Systems.
  - The retrieval system searches for chunks that are most similar to the query and forwards only those fragments to the language model.
  - To address the limitations of “zooming in” and “zooming out” of the document, many practical systems introduce an additional reasoning layer before final generation.

- Multi-step reasoning approach.
  - First, the chunks of interest are retrieved, analyzed, and summaries together with observations are generated.
  - Then, the results are merged and aggregated.
  - Then the prompt can be optimized, and the final step is for the LLM to use the optimized prompt, along with the aggregated summaries, to reason and generate the final response. 

- Global reasoning workflows are closely related to hierarchical reasoning systems because,
  - at the lowest level, chunks contain local information.
  - At intermediate levels, summaries capture section-level meaning.
  - At higher levels: aggregated summaries represent the document globally.

#### Simple RAG/Naive RAG

- chunking - Chunking Strategy: Defines how source documents are split into smaller, coherent segments.
- embedding - Embedding Strategy: Each chunk is transformed into a numerical representation called an embedding.
  - Embedding models convert text into high-dimensional vectors such that semantically similar text fragments become mathematically close to one another.
  - This allows the system to search documents based on meaning rather than exact keyword matches.
  - Options include
    - TF-IDF
    - Word2Vec
    - Sentence-BERT
    - or modern OpenAI embeddings.
- searching - Search/Retrieval Strategy: When a user submits a query, the query itself is also embedded into the vector space.
  - The system then computes similarity scores between the query embedding and all document chunks.
  - Options include:
    - brute-force nearest neighbor search.
    - FAISS approximate nearest neighbor (ANN)
    - MemVid
  - The strategy also depends on dataset size, latency requirements, and hardware constraints.
- scoring - Scoring Strategy: Chunks with the highest similarity scores are assumed to be most relevant to the question.

- Ranking and Aggregation of the Chunks
  - After retrieval, the top-k most relevant chunks are selected and aggregated into a new context window. 
    - This step is more important than it initially appears.
    - Simply retrieving relevant chunks is not always sufficient. 
    - Retrieved chunks may overlap, contain redundant information, or miss important supporting context.
    - Additional ranking strategies are therefore often used, such as the re-ranking models, metadata filtering, hybrid retrieval, or the heuristic aggregation of methods.
- Final Step is Generation
  - final step is the generation of the answer based on the selected context + instructions + prompts

### The Two-Step Global Reasoning Strategy

A simplified workflow looks like this:

- Split the document into chunks.
- Analyze each chunk independently.
- Generate local summaries or observations.
- Aggregate these intermediate summaries.
- Construct a global representation of the document.
- Answer the original question using the aggregated context.

- The difference may appear subtle, but architecturally it is extremely important.
  - This means that the model is no longer forced to compress all reasoning into one generation step.
  - Instead, the system gradually builds higher-level abstractions over the document.
  - A global reasoning approach mirrors how we read long documents.
  - We rarely memorize every sentence individually. Instead, we continuously compress information into higher-level mental representations while reading.

#### Query Rewriting

- Another important component of global reasoning is query rewriting.
  - Highly specific user questions are often difficult to use directly during chunk summarization because they bias the model toward local retrieval behavior.
  - Instead, the system may first reformulate the query into a broader analytical objective.

For example:

- Original query: “Is the proposal well thought out?”
- Rewritten reasoning objective: “Analyze the coherence, structure, feasibility, and consistency of the document.”

This broader reasoning instruction allows the chunk-level analyses to focus on extracting higher-level signals rather than searching for explicit keywords.


### Local and Global Reasoning Together
In practice, it is best to combine the local and global strategies.

Local retrieval pipelines for deterministic questions,
And global reasoning workflows for abstract or holistic evaluations.

This hybrid approach is one of the key architectural patterns emerging in modern agentic systems.

In many ways, this represents a shift from prompt engineering toward reasoning engineering: designing workflows that allow language models to operate on information at multiple levels of abstraction.


## Company custom AI agents

- [Viktor Farcic on github](https://github.com/vfarcic)
- [How to Build an AI Agent That Manages Your Kubernetes Cluster](https://medium.com/devops-ai-decoded/how-to-build-an-ai-agent-that-manages-your-kubernetes-cluster-753e1d1fa8ed)

### AI Agent Architecture

See:
- [AI agent architecture](https://youtu.be/98yYcWwD95I?si=4okTItWDnFBRBPDt&t=674)
- [DevOps AI Toolkit](https://github.com/vfarcic/dot-ai)


- Summary
  - read through all company documentation and translate for llm use in vector DB.
  - agent handle requests and uses vector db as part of the knowledge base.
  - guardrails reduce the likelyhood the agent accidentaly execute destructive commands.


```mermaid
graph LR;
  Agent;
  git[git repos]-->inpipeline[Ingestion pipeline];
  concluence-->inpipeline;
  slack-->inpipeline;
  jira-->inpipeline;
  inpipeline--embed-->emodel[Embeding Model];
  emodel--store-->db[Vector DB];
  Agent--query-->equery[Embeded qiery];
  equery--search-->db;
  db--relevant results-->Agent;
  Agent--track-->stm[Short-term memory];
  Agent--feed back learnings-->kb[knowledge base];
  kb--enrich future interactions-->Agent;
```

- Semantic search - 
- Agent
- Ingestion pipeline - continually scan the sources
- Embedding model - converts text into numerical vectors.
  - OpenAI - textembding model large
  - Open source - bgm3
- Short-term memory - so agent can keep track of what it is doing.
  - steps
  - tool calse
  - Results
- Vector DB
  - quadrant
  - pincone
  - pgvector
  - viviate (maybe with a W)


Can also use knowlege graphs.

### Multi-agent Orchestration

See: [Multi-agent Orchestration](https://youtu.be/98yYcWwD95I?si=KRYB7F9nyqCk9qvm&t=795)

```mermaid
graph LR;
  codA[Coding agent]--MCP-->Agent;
  Others[Custom apps/support tools/CI-CD]--rest HTTP-->Agent;
  WebUI[Web UI]--rest HTTP-->Agent;
```

Run the agents in k8s.

- Agent(s) - Narrow agents the go deep.
  - Coding agent
  - Kubernetes agent
  - incident agent
- Coding agent
  - Claude code.
  - Cursor.
  - Winsurf.
  - ...
- dedicated orchestration - migh be required.
- Mesh - some dedicated agents might be connected via mesh.
- MCP - Model Context Protocol
  - modelcontextprotocol.io
  -  [](https://github.com/modelcontextprotocol)

### Agent security an observability

See: [Agent security an observability](https://youtu.be/98yYcWwD95I?si=Qj7qjbxM1haqBW1N&t=1081)

```mermaid
graph TD;
  llm[LLM Decision]-->gr[Guardrails];
  gr--Blocked-->Rejected;
  gr--Allowed-->pac[Permissions and Access Contol];
  pac-->agid[Agent Identity];
  agid--critical operations-->human[Human-in-the-loop];
  agid--routine operation-->Execute;
  human--Approve-->Execute;
  human--reject-->Rejected;
```

- Guardrails - hard limits on what the llm can and cannot do.
  - The llm might halucinate and issue a destructive command.
  - The guardrails are there to ensure the destructive commands are not executed.
- Human - in the loop to ensure no one gets page at 0300 because an agent decided to scale critical infrastructure to zero.


#### Observability

- Trace every step of the agentic loop.
  - what the user asked
  - what the llm decided
  - which tools the llm called
  - what results came back
  - what the final response was
- Tack performance metrics
  - Success rate
  - latency
  - cost
  - to track
    - how often does an agent solve a users problem
    - how many tool call does it take
    - how long does a typical interaction last.

- Undetermanistic
  - Inputs
  - Processing
  - Outputs

- Opentelemetry
  - genai sematic conventions.
  - libraries
    - openllm metry
    - llm instrumentation

- trace
  - agent http calls.
  - agent db queries
  - agent llm calls
  - tool executions

- langfuse
- arisefannings
- langsmith

#### keep cost down using routing inside the agent.

- use powerful model for
  - reasoning
- use cheap model for
  - summarize
  - classify

#### Testing and evaluation

See: [evaluation](https://youtu.be/98yYcWwD95I?si=ue7b_E2OrGSL7WV0&t=1396)

Use the observability data to evaluate 

```mermaid
graph LR;
  User-->Agent;
  Agent--collect traces-->data[Observability data];
  data--Analyze-->Patterns;
  Patterns-->failures[Tool call failures];
  Patterns-->wrong[Wrong answers];
  Patterns--improve-->Agent;
```

The analazies feeds into improvements.

- better system context.
- better tool descriptions.
- different models.
- updated knowledge.

TODO add vfarcic relevant github links.
