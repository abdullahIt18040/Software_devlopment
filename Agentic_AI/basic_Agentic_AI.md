# Agentic AI (Artificial Intelligence)

## 1. What is Agentic AI?

**English Definition:**

Agentic AI is a type of Artificial Intelligence that can independently understand goals, make decisions, plan tasks, use tools, and take actions to achieve a specific objective with minimal human intervention.

**বাংলা ব্যাখ্যা:**

Agentic AI হলো এমন এক ধরনের Artificial Intelligence, যা মানুষের দেওয়া লক্ষ্য বুঝতে পারে, নিজে পরিকল্পনা করতে পারে, সিদ্ধান্ত নিতে পারে এবং বিভিন্ন Tool ব্যবহার করে স্বয়ংক্রিয়ভাবে কাজ সম্পন্ন করতে পারে।

**Example:**

User: Find the best flight from Dhaka to London under $700.

Agentic AI can:
1. Search available flights.
2. Compare flight prices.
3. Select a suitable flight.
4. Prepare booking details.
5. Complete the booking after user authorization.

---

## 2. Major Components of Agentic AI

### 1. Planning

**Definition:** Breaks a complex goal into smaller tasks and creates a step-by-step plan.

**বাংলা:** বড় কাজকে ছোট ছোট ধাপে ভাগ করে পরিকল্পনা তৈরি করে।

Example: Dividing a software development task into coding, testing, and deployment.

### 2. Memory

**Definition:** Stores previous interactions, information, and past experiences for future use.

**বাংলা:** আগের তথ্য, কথোপকথন ও অভিজ্ঞতা সংরক্ষণ করে।

Types of Memory:
- Short-term Memory: Stores temporary information.
- Long-term Memory: Stores information for future use.

### 3. Reasoning

**Definition:** Analyzes information, evaluates different options, and makes logical decisions.

**বাংলা:** তথ্য বিশ্লেষণ করে বিভিন্ন বিকল্প মূল্যায়ন এবং যুক্তিসংগত সিদ্ধান্ত গ্রহণ করে।

### 4. Tool Usage

**Definition:** Uses external tools such as APIs, databases, browsers, and software applications to perform tasks.

**বাংলা:** API, Database, Browser ইত্যাদি ব্যবহার করে কাজ সম্পন্ন করে।

Examples:
- REST API
- Database
- Web Browser
- Python
- External Applications

### 5. Perception

**Definition:** Collects and understands information from the environment, such as text, images, audio, and user inputs.

**বাংলা:** পরিবেশ থেকে তথ্য সংগ্রহ ও বুঝতে পারে।

### 6. Action / Execution

**Definition:** Executes planned tasks using available tools and resources.

**বাংলা:** পরিকল্পনা অনুযায়ী বাস্তবে কাজ সম্পন্ন করে।

### 7. Feedback and Evaluation

**Definition:** Evaluates the results of actions and determines whether the goal has been achieved.

**বাংলা:** কাজের ফলাফল যাচাই করে এবং লক্ষ্য অর্জিত হয়েছে কি না তা নির্ধারণ করে।

---

## 3. Working Mechanism of Agentic AI

Agentic AI generally follows a continuous feedback loop.

```text
        User Goal / Input
               |
               v
           Perception
               |
               v
       Reasoning & Planning
               |
               v
         Tool Selection
               |
               v
       Action / Execution
               |
               v
      Feedback & Evaluation
               |
               v
        Goal Achieved?
           /       \
         No         Yes
         |           |
         v           v
     Re-plan       Finish
         |
         +----> Repeat the Loop
```

### Steps Explanation

1. **Goal/Input:** Receives an objective from the user.
2. **Perception:** Understands the input and environment.
3. **Reasoning:** Analyzes the problem and available information.
4. **Planning:** Creates a step-by-step plan.
5. **Tool Selection:** Selects appropriate tools or APIs.
6. **Action:** Executes the planned tasks.
7. **Feedback:** Evaluates the results and repeats the process if necessary.

**বাংলা:** Agentic AI প্রথমে লক্ষ্য বুঝে, তারপর পরিকল্পনা তৈরি করে, Tool ব্যবহার করে কাজ সম্পন্ন করে এবং ফলাফল যাচাই করে। লক্ষ্য অর্জিত না হলে আবার পরিকল্পনা ও কাজের ধাপ শুরু করে।

---
### Standard Chatbot = সাধারণ চ্যাটবট।

Definition: A Standard Chatbot is an AI-based program that interacts with users ..User input or asked  Question it provides answer  according to their questions based on predefined rules or trained language models.


| Feature | Standard Chatbot | Agentic AI |
|---|---|---|
| Main Purpose | Answer questions | Achieve goals |
| Working | Responds to prompts | Plans and executes tasks |
| Decision Making | Limited | Autonomous decision-making |
| Planning | Usually limited | Multi-step planning |
| Memory | Often limited | Can maintain context and memory |
| Tool Usage | Limited or predefined | Can use multiple external tools |
| Execution | Mostly generates responses | Can perform actions |
| Feedback | Usually responds once | Evaluates and repeats actions |

### Simple Example

**Standard Chatbot:**

User: How can I send an email?

Chatbot: Open Gmail, click Compose, write your message, and click Send.

**Agentic AI:**

User: Send an email to my manager about today's project progress.

Agentic AI:
1. Understands the request.
2. Prepares an email draft.
3. Uses Gmail API.
4. Requests authorization if required.
5. Sends the email after approval.

---

## 5. Real-World Applications of Agentic AI

| Sector | Applications |
|---|---|
| Banking | Fraud detection, transaction monitoring |
| Healthcare | Appointment scheduling, data analysis |
| Education | Personalized learning, automated assessment |
| E-commerce | Product recommendations, order management |
| Software Development | Bug detection, code generation, testing |
| Customer Service | Automated customer support |

---
- AI Agent = The intelligent entity that performs tasks.
- Agentic AI = The autonomous, goal-oriented approach to performing tasks.
সহজভাবে: AI Agent হলো কর্মী, আর Agentic AI হলো সেই কর্মীকে স্বায়ত্তশাসিতভাবে লক্ষ্য অর্জনের জন্য কাজ করানোর পদ্ধতি।

# Agentic AI vs Generative AI

## 1. What is Generative AI?

**English Definition:**

Generative AI is a type of Artificial Intelligence that can generate new content such as text, images, audio, video, and computer code based on user input.

**বাংলা ব্যাখ্যা:**

Generative AI হলো এক ধরনের কৃত্রিম বুদ্ধিমত্তা, যা ব্যবহারকারীর দেওয়া ইনপুট বা নির্দেশনার ভিত্তিতে নতুন Text, Image, Audio, Video এবং Code তৈরি করতে পারে।

### Examples

1. ChatGPT – Generates text and code.
2. Google Gemini – Generates text and images.
3. DALL-E – Generates images.
4. GitHub Copilot – Generates code.

---

## 2. What is Agentic AI?

**English Definition:**

Agentic AI is an AI approach that enables systems to autonomously reason, plan, make decisions, use tools, and execute multiple steps to achieve specific goals with minimal human intervention.

**বাংলা ব্যাখ্যা:**

Agentic AI হলো এমন একটি AI পদ্ধতি, যার মাধ্যমে AI নিজে যুক্তি প্রয়োগ করতে পারে, পরিকল্পনা করতে পারে, সিদ্ধান্ত নিতে পারে, বিভিন্ন Tool ব্যবহার করতে পারে এবং একাধিক ধাপে কাজ সম্পন্ন করে নির্দিষ্ট লক্ষ্য অর্জন করতে পারে।

### Example

**User:** Develop a Student Management System using Spring Boot.

Agentic AI can:

1. Understand the requirements.
2. Plan the project structure.
3. Generate Java code.
4. Create database entities.
5. Develop REST APIs.
6. Run tests.
7. Identify and fix errors.

---

## 3. Difference Between Generative AI and Agentic AI

| Feature | Generative AI | Agentic AI |
|---|---|---|
| Main Purpose | Generate new content | Achieve specific goals |
| Focus | Content generation | Task execution |
| Working | Generates responses based on prompts | Plans and executes multiple steps |
| Decision Making | Primarily generates content | Can make decisions autonomously |
| Planning | Not necessarily required | Often uses multi-step planning |
| Tool Usage | May use external tools | Often uses multiple tools |
| Autonomy | Usually prompt-driven | Goal-oriented and autonomous |
| Output | Text, images, audio, video, code | Completed tasks or actions |
| Example | ChatGPT generating Java code | AI agent creating and testing a Java project |

---

## 4. How Do They Work Together?

Generative AI and Agentic AI are not competitors. They can work together.

- **Generative AI:** Generates content.
- **Agentic AI:** Plans and executes tasks.
- **LLM:** Can act as the reasoning engine of an AI Agent.

### Example: Software Development

**User Goal:** Create a Student Management System using Spring Boot.

```text
             User Goal
                 |
                 v
             Agentic AI
                 |
          Planning & Reasoning
                 |
                 v
            Generative AI
                 |
          Generate Java Code
                 |
                 v
          Tools & Execution
                 |
       +---------+---------+
       |         |         |
      IDE     Database   Testing
       |         |         |
       +---------+---------+
                 |
                 v
        Completed Application
```

**বাংলা ব্যাখ্যা:**

1. Agentic AI প্রথমে ব্যবহারকারীর লক্ষ্য বুঝবে।
2. কাজের পরিকল্পনা তৈরি করবে।
3. Generative AI ব্যবহার করে Java Code তৈরি করবে।
4. IDE, Database এবং Testing Tools ব্যবহার করবে।
5. Code পরীক্ষা করবে এবং প্রয়োজন হলে Error Fix করবে।

---
<img width="895" height="249" alt="image" src="https://github.com/user-attachments/assets/846a39b5-c2e2-48c8-95be-08dc169f258e" />

# LLM (Large Language Model)

## 1. What is LLM?

**Full Form:** Large Language Model

**English Definition:**

A Large Language Model (LLM) is a type of Artificial Intelligence model trained on a large amount of text data to understand, process, and generate human-like text.

**বাংলা ব্যাখ্যা:**

LLM (Large Language Model) হলো এক ধরনের Artificial Intelligence Model, যা বিপুল পরিমাণ Text Data দিয়ে প্রশিক্ষিত হয় এবং মানুষের ভাষা বুঝতে, বিশ্লেষণ করতে ও মানুষের মতো Text তৈরি করতে পারে।

**Simply:** LLM হলো এমন একটি AI Model, যা মানুষের ভাষা বুঝতে এবং মানুষের মতো উত্তর তৈরি করতে পারে।

### Examples of LLM

1. GPT (OpenAI)
2. Gemini (Google)
3. Claude (Anthropic)
4. Llama (Meta)
5. DeepSeek

---

## 2. Why is it Called a Large Language Model?

- **Large:** It is trained using a large amount of data and often has billions of parameters.
- **Language:** It works with human language, such as English and Bangla.
- **Model:** It is a trained mathematical AI model that learns patterns from data.

**বাংলা ব্যাখ্যা:**

- Large = বিপুল পরিমাণ Data ও অনেক Parameters।
- Language = মানুষের ভাষা।
- Model = প্রশিক্ষিত AI মডেল।

---

## 3. Major Components / Concepts of LLM

### 1. Training Data

**Definition:** Training data is the large collection of text and other data used to train an LLM.

**বাংলা:** LLM-কে প্রশিক্ষণ দেওয়ার জন্য ব্যবহৃত বিপুল পরিমাণ তথ্য।

Example: Books, Articles, Websites, and Documents.

### 2. Tokenization

**Definition:** Tokenization is the process of breaking text into smaller units called tokens.

**বাংলা:** Text-কে ছোট ছোট অংশে বা Token-এ বিভক্ত করার প্রক্রিয়াকে Tokenization বলে।

Example:

```text
Input: I love programming.

Tokens: ["I", "love", "programming", "."]
```

*Note: Actual tokenization depends on the tokenizer; a token can be a word, part of a word, or a character.*

### 3. Embedding

**Definition:** Embedding converts tokens into numerical vectors that represent their meaning and relationships.

**বাংলা:** Token-কে Numerical Vector-এ রূপান্তর করার প্রক্রিয়াকে Embedding বলে, যা শব্দের অর্থ ও সম্পর্ক প্রকাশ করতে সাহায্য করে।

### 4. Transformer Architecture

**Definition:** Transformer is a neural network architecture that uses attention mechanisms to process relationships between tokens.

**বাংলা:** Transformer হলো একটি Neural Network Architecture, যা Attention Mechanism ব্যবহার করে Text-এর বিভিন্ন শব্দ বা Token-এর মধ্যে সম্পর্ক বুঝতে পারে।

### 5. Attention Mechanism

**Definition:** Attention Mechanism helps the model focus on the most relevant parts of the input when processing information.

**বাংলা:** Attention Mechanism ইনপুটের গুরুত্বপূর্ণ অংশগুলোর ওপর বেশি গুরুত্ব দিতে সাহায্য করে।

### 6. Parameters

**Definition:** Parameters are the internal numerical values learned by an AI model during training.

**বাংলা:** Training-এর সময় AI Model যে অভ্যন্তরীণ Numerical Values শিখে, সেগুলোকে Parameters বলে।

### 7. Fine-Tuning

**Definition:** Fine-tuning is the process of further training a pre-trained model on a specific dataset or task.

**বাংলা:** আগে থেকে প্রশিক্ষিত AI Model-কে নির্দিষ্ট কাজের জন্য অতিরিক্ত Data দিয়ে আবার প্রশিক্ষণ দেওয়াকে Fine-Tuning বলে।

---

## 4. How Does an LLM Work?

LLM generally follows these steps to generate a response.

```text
       User Input / Prompt
                |
                v
           Tokenization
                |
                v
            Embedding
                |
                v
       Transformer Architecture
                |
                v
         Attention Mechanism
                |
                v
        Next Token Prediction
                |
                v
          Text Generation
                |
                v
          Final Response
```

### Step-by-Step Explanation

1. **User Input:** Receives a question or prompt from the user.
2. **Tokenization:** Converts the input text into smaller units called tokens.
3. **Embedding:** Converts tokens into numerical vectors.
4. **Transformer:** Processes the tokens and their relationships.
5. **Attention:** Focuses on relevant information.
6. **Next Token Prediction:** Predicts the next token based on the context.
7. **Text Generation:** Generates the final response token by token.

**বাংলা ব্যাখ্যা:**

LLM প্রথমে ব্যবহারকারীর প্রশ্ন গ্রহণ করে। এরপর Text-কে Token-এ ভাগ করে Numerical Vector-এ রূপান্তর করে। Transformer ও Attention Mechanism ব্যবহার করে Context বিশ্লেষণ করে এবং পরবর্তী Token অনুমান করে ধাপে ধাপে উত্তর তৈরি করে।

---

## 5. What is Transformer Architecture?

**Definition:**

Transformer is a Deep Learning architecture that uses self-attention mechanisms to understand relationships between different tokens in a sequence.

**বাংলা ব্যাখ্যা:**

Transformer হলো একটি Deep Learning Architecture, যা Self-Attention ব্যবহার করে একটি বাক্যের বিভিন্ন শব্দ বা Token-এর মধ্যে সম্পর্ক বুঝতে পারে।

### Main Components of Transformer

1. **Encoder:** Processes and represents input information.
2. **Decoder:** Generates output based on input information.

**Important:** Some Transformer models use both Encoder and Decoder, while others use only one.

Examples:

| Model | Architecture |
|---|---|
| BERT | Encoder-only |
| GPT | Decoder-only |
| T5 | Encoder-Decoder |

---

## 6. Applications of LLM

| Application | Example |
|---|---|
| Text Generation | Writing articles and emails |
| Code Generation | Generating Java and Python code |
| Translation | English to Bangla translation |
| Summarization | Summarizing long documents |
| Question Answering | Answering user questions |
| Chatbots | ChatGPT and other AI assistants |
| Text Classification | Categorizing documents |

---

## 7. Advantages of LLM

1. Understands human language.
2. Generates human-like text.
3. Supports multiple languages.
4. Helps in code generation.
5. Summarizes large documents.
6. Supports question answering.
7. Automates language-related tasks.

## 8. Limitations of LLM

1. Can generate incorrect information.
2. May produce hallucinations.
3. Requires large computational resources.
4. May generate biased responses.
5. Knowledge may be outdated.
6. Does not always understand information like a human.

---

## 9. Difference Between AI, ML, DL, and LLM

| Technology | Meaning |
|---|---|
| AI | Artificial Intelligence |
| ML | Machine Learning |
| DL | Deep Learning |
| LLM | Large Language Model |

### Relationship

```text
Artificial Intelligence (AI)
          |
          v
    Machine Learning (ML)
          |
          v
     Deep Learning (DL)
          |
          v
       LLM (Some DL Models)
```

**Note:** LLMs are generally based on Deep Learning, but not every Deep Learning model is an LLM.

---

## 10. LLM vs Generative AI vs Agentic AI

| Feature | LLM | Generative AI | Agentic AI |
|---|---|---|---|
| Meaning | Large Language Model | AI that generates content | AI that achieves goals autonomously |
| Main Purpose | Understand and generate language | Create new content | Plan and execute tasks |
| Output | Mainly text and tokens | Text, images, audio, video, code | Completed tasks or actions |
| Example | GPT, Llama | ChatGPT, DALL-E | Autonomous task-execution agent |

**Important Relationship:**

- LLM is a type of AI model.
- Generative AI is a category of AI systems that generate new content.
- Agentic AI focuses on autonomous goal-oriented behavior.
- LLMs can be used as the reasoning engine of Agentic AI.

---

# Tool Calling in AI (Function Calling)

## 1. What is Tool Calling?

**Definition:**

Tool Calling is a capability of an AI model that allows it to request external tools, functions, or APIs to perform tasks and retrieve information.

**বাংলা ব্যাখ্যা:**

Tool Calling হলো AI-এর এমন একটি ক্ষমতা, যার মাধ্যমে AI প্রয়োজন অনুযায়ী বাইরের Tool, Function অথবা API ব্যবহার করার অনুরোধ করে কোনো কাজ সম্পন্ন করতে বা তথ্য সংগ্রহ করতে পারে।

**Examples:**
- Google Search API
- Calculator
- Weather API
- Database API
- Gmail API
- Python Code Execution

## 2. Why is Tool Calling Needed?

An LLM has some limitations:
- It may not have real-time information.
- It cannot directly access a database by itself.
- It cannot independently execute external operations.
- It may need external tools for complex calculations.

**Solution:** Tool Calling allows an AI application to connect with external tools and services.

## 3. How Does Tool Calling Work?

Example: User asks, "What is the weather in Dhaka?"

```text
1. User Input
      |
      v
2. AI Model Understands the Request
      |
      v
3. AI Selects the Weather Tool
      |
      v
4. AI Generates a Tool Call Request
      |
      v
5. Application Executes the Weather API
      |
      v
6. API Returns Weather Information
      |
      v
7. AI Model Processes the Result
      |
      v
8. Final Answer to the User
```

**Important:** The AI model requests the tool call. The application or runtime executes the actual tool and returns its result to the model.

## 4. Real-Life Examples

| User Request | Tool Used |
|---|---|
| What is 25 × 20? | Calculator |
| What is the weather in Dhaka? | Weather API |
| Find information about AI | Google Search API |
| Show student information | Database API |
| Send an email | Gmail API |

## 5. Tool Calling Example in Java Spring Boot

Suppose an AI application needs to find a student from a database.

**Step 1: Tool/Function Definition**

```java
public Student getStudentById(Long id) {
    return studentRepository.findById(id)
        .orElseThrow(() ->
            new RuntimeException("Student not found"));
}
```

**Step 2: AI Requests the Tool**

```text
Tool Name: getStudentById
Arguments:
{
    "id": 101
}
```

**Step 3: Application Executes the Function**

The Spring Boot application calls the function and retrieves student information from the database.

**Step 4: Tool Returns the Result**

```json
{
    "id": 101,
    "name": "Abdullah",
    "department": "ICT"
}
```

**Step 5: AI Generates the Final Answer**

```text
Student ID: 101
Name: Abdullah
Department: ICT
```

## 6. Tool Calling vs Function Calling

| Tool Calling | Function Calling |
|---|---|
| Broader concept | A common form of tool calling |
| Can involve APIs, search, databases, and other tools | Usually involves calling a defined function |
| Used to interact with external capabilities | Used to execute a specific function |

**Note:** In many AI frameworks, these terms are used interchangeably.

## 7. Normal AI Response vs Tool Calling

| Normal AI Response | Tool Calling |
|---|---|
| Generates an answer from its available context | Requests an external tool |
| May not access live information | Can retrieve live information through tools |
| Does not require external execution | Requires application/runtime execution |
| Example: Explain Java | Example: Search the latest Java version |

## 8. Benefits of Tool Calling

1. Access to real-time information.
2. Database integration.
3. Automation of tasks.
4. Complex calculations.
5. Integration with external APIs.
6. More useful AI applications.

## 9. Limitations of Tool Calling

1. Depends on external tools and APIs.
2. API failures can interrupt tasks.
3. Requires proper security and authorization.
4. Incorrect tool selection can produce incorrect results.
5. Tool execution may increase response time.

## 10. Relationship Between LLM, Tool Calling, AI Agent and Agentic AI

| Concept | Meaning |
|---|---|
| LLM | Understands and generates human-like language |
| Tool Calling | Allows an AI application to request external tools |
| AI Agent | An intelligent system that perceives, reasons, and takes actions toward a goal |
| Agentic AI | An AI approach that emphasizes autonomous planning and multi-step task execution |

**Example:**

An AI agent can use an LLM to understand a request, Tool Calling to access a database, and external APIs to complete a task.

# Autonomous System in AI

## 1. What is an Autonomous System?

**Definition:**

An Autonomous System is a system that can operate, make decisions, and perform tasks independently with minimal human intervention.

**বাংলা অর্থ:** স্বায়ত্তশাসিত ব্যবস্থা / স্বাধীনভাবে পরিচালিত সিস্টেম।

**বাংলা ব্যাখ্যা:**

Autonomous System হলো এমন একটি সিস্টেম, যা মানুষের খুব কম হস্তক্ষেপে নিজে নিজে কাজ করতে, সিদ্ধান্ত নিতে এবং নির্দিষ্ট লক্ষ্য অর্জন করতে পারে।

**Example:**

A self-driving car can:
- Detect roads and obstacles.
- Identify traffic signals.
- Make driving decisions.
- Control speed and direction.
- Reach a destination with limited human intervention.

## 2. Characteristics of an Autonomous System

| Characteristic | Explanation |
|---|---|
| Autonomy | Operates independently |
| Perception | Understands its environment |
| Decision-Making | Makes decisions based on available information |
| Planning | Plans steps to achieve goals |
| Action | Performs tasks |
| Adaptability | Adjusts to changing conditions |
| Learning | Improves performance through experience (in learning-based systems) |

## 3. How Does an Autonomous System Work?

```text
       Environment
            |
            v
        Perception
            |
            v
        Reasoning
            |
            v
         Planning
            |
            v
          Action
            |
            v
        Evaluation
            |
            v
    Environment Feedback
            |
            +------> Repeat
```

**Working Steps:**

1. **Perception:** Collects information from the environment.
2. **Reasoning:** Analyzes the collected information.
3. **Planning:** Decides what steps to take.
4. **Action:** Performs the required task.
5. **Evaluation:** Checks the result and adjusts if necessary.

## 4. Examples of Autonomous Systems

1. Self-driving cars.
2. Autonomous robots.
3. Drones.
4. Smart home systems.
5. Autonomous industrial machines.
6. AI-powered virtual agents.

## 5. Autonomous System vs Automated System

| Autonomous System | Automated System |
|---|---|
| Can make decisions independently | Follows predefined rules or instructions |
| Can adapt to changing situations | Usually performs predefined tasks |
| Requires minimal human intervention | Often requires predefined configuration or supervision |
| Example: Self-driving car | Example: Automatic washing machine |

**Remember:**

- Automated = Follows predefined instructions.
- Autonomous = Makes decisions and operates independently.

## 6. Autonomous System vs AI Agent

| Autonomous System | AI Agent |
|---|---|
| A system that operates independently | An intelligent entity that perceives, reasons, and takes actions |
| Focuses on independent operation | Focuses on goal-oriented intelligent behavior |
| May use AI or non-AI technology | Usually uses AI techniques |
| Example: Autonomous robot | Example: AI assistant that plans and performs tasks |

**Important:** An AI Agent can be autonomous, but not every AI Agent is fully autonomous.

## 7. Advantages of Autonomous Systems

1. Reduces human effort.
2. Performs repetitive tasks efficiently.
3. Can operate continuously.
4. Makes decisions quickly.
5. Improves productivity.
6. Can work in dangerous environments.

## 8. Limitations of Autonomous Systems

1. High development cost.
2. Security risks.
3. Technical failures.
4. Difficulties in unexpected situations.
5. Requires monitoring and maintenance.
6. May make incorrect decisions.


