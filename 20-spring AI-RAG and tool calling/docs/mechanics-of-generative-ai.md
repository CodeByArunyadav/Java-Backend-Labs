# The Mechanics of Generative AI

A practical introduction for Java developers working with Large Language
Models (LLMs), Spring AI, and local model runtimes such as Ollama.

## 1. The Paradigm Shift: Deterministic vs. Probabilistic Systems

Traditional Java applications are usually designed around
**deterministic logic**. Given the same input and the same application
state, a function is expected to produce the same output.

``` java
int add(int a, int b) {
    return a + b;
}
```

For example, `add(2, 3)` returns `5`. The program follows explicitly
written instructions.

Generative AI introduces a different model: **probabilistic
generation**. An LLM does not normally execute a hand-written rule for
every possible question. It processes the input and estimates which
token is most likely to come next, based on patterns learned during
training.

For example, when asked:

> What is the capital of France?

the model assigns probabilities to possible next tokens. `Paris` is
likely to receive a high probability, but the model is generating a
response rather than performing a guaranteed database lookup.

### What changes for developers?

With conventional software, developers primarily define business rules
and control flow. With LLM applications, developers also design and
manage:

-   **Instructions:** What task should the model perform?
-   **Context:** What information should the model use?
-   **Retrieval:** Which external documents or records should be
    supplied?
-   **Orchestration:** Which models, tools, APIs, and application
    services should work together?
-   **Validation:** How should generated output be checked before the
    application uses it?

The key mental shift is from writing every response as an explicit rule
to **orchestrating a model and controlling the context around it**.

> Important: LLM output is not guaranteed to be correct. Models can
> produce plausible-sounding but false information, often called
> *hallucinations*. Use validation, grounding, and application-level
> safeguards for important tasks.

## 2. LLMs and the Transformer Architecture

Modern LLMs---including GPT-family models, Llama, and Claude---are based
on Transformer-style neural network techniques. The Transformer
architecture was introduced in the 2017 research paper *Attention Is All
You Need*.

**Interactive resource:** [The Transformer Explainer by Polo Club of
Data Science](https://poloclub.github.io/transformer-explainer/)

### 2.1 From RNNs to Transformers

Earlier sequence models, such as Recurrent Neural Networks (RNNs),
processed sequences step by step. This made it difficult to efficiently
capture relationships between distant words.

Transformers use an **attention mechanism** to model relationships
between tokens. During the input-processing stage, a Transformer can
process token representations in parallel, while attention helps each
token incorporate information from other relevant tokens.

Consider these sentences:

-   "The animal didn't cross the street because **it** was too tired."
-   "The animal didn't cross the street because **it** was too wide."

The word `it` refers to the animal in the first sentence and the street
in the second. Attention helps the model represent these
context-dependent relationships.

### 2.2 What is Attention?

At a high level, attention lets the model calculate how much different
tokens should influence the representation of a particular token.

A common description uses three learned projections:

-   **Query (Q):** What information is this token looking for?
-   **Key (K):** What information does each token offer?
-   **Value (V):** What information can each token contribute?

The attention calculation compares queries with keys, converts the
scores into weights, and uses those weights to combine value vectors.

You do not need to implement this mathematics to use Spring AI, but
understanding the concept helps explain why context and token
relationships matter.

### 2.3 What Are Parameters?

A model's parameters are the learned numerical weights inside its neural
network.

For example, in a model name such as `Llama-3-8B`, `8B` generally
indicates approximately **8 billion parameters**.

Parameters are not a database of individually stored facts. They are
numerical values learned during training that help the model produce
useful representations and predictions.

A larger parameter count can increase a model's capacity, but it does
**not** automatically mean that the model is better at every task.
Quality also depends on training data, architecture, fine-tuning,
inference methods, and other factors.

Larger models generally require more memory and compute to run. For
local inference, the required memory also depends on numerical
precision, quantization, context length, and runtime overhead.

## 3. The Unit of Computation: Tokens

LLMs process text as **tokens**, not as ordinary words. A tokenizer
converts text into token IDs---integers that the model can process.

### 3.1 Tokenization

A token may represent:

-   A complete word
-   Part of a word
-   Punctuation
-   Whitespace or a combination of characters

For example, a common word such as `apple` may be represented by one
token, while a less common or longer word such as `implementation` may
be split into multiple tokens. The exact split depends on the tokenizer.

### 3.2 Tokens and Word Count

A rough English-language estimate is:

-   1 token is often around ¾ of a word.
-   1,000 tokens are often around 750 words.

This is only an approximation. Code, URLs, numbers, punctuation, and
non-English languages can tokenize differently.

### 3.3 Why Tokens Matter to Developers

**1. Cost**

Many hosted model APIs charge based on the number of input and output
tokens. Pricing differs by model and provider; input tokens are often
priced differently from output tokens.

**2. Context Window**

A model's context window is the maximum amount of token content it can
consider in a request. It can include:

-   System and developer instructions
-   The user's prompt
-   Conversation history
-   Retrieved documents
-   Tool results
-   Space needed for the generated response

For example, a model may advertise a context window of 8K or 128K
tokens. The exact limits and accounting rules vary by model and
provider.

If the request exceeds the supported context limit, the API may reject
it, or an application/framework may need to truncate or otherwise manage
the content. Do not assume the model will automatically retain the most
important information.

**3. Latency**

LLM response generation is generally autoregressive: after processing
the input, the model generates output tokens one after another. More
generated tokens usually mean more generation work and higher latency.

The relationship is not always a simple 10-to-1 ratio. Actual latency
depends on the model, hardware, provider, batching, output-token speed,
and request size.

## 4. Hyperparameters: Controlling Generation

When calling a model through an API or a framework such as Spring AI,
developers can configure generation options. Two common options are
**temperature** and **top-p**.

### 4.1 Temperature

Temperature changes how sharply or broadly the model samples from its
next-token probability distribution.

-   **Low temperature (for example, 0.0--0.2):** More predictable and
    conservative output.
-   **Moderate temperature (for example, 0.3--0.7):** A balance between
    consistency and variation.
-   **Higher temperature (for example, 0.8--1.0 or above):** More varied
    and potentially more creative output.

Typical use cases:

  Task                       Suggested starting point
  ------------------------ --------------------------
  Structured extraction                      0.0--0.2
  Classification                             0.0--0.2
  Technical explanations                     0.2--0.5
  Brainstorming                              0.7--1.0
  Creative writing                           0.7--1.0

These are starting points, not universal settings. The available range
and behavior depend on the model and provider.

A temperature of `0` is often used for highly predictable output, but it
does not guarantee identical results in every system. Provider
infrastructure and model implementation can affect reproducibility.

### 4.2 Top-P (Nucleus Sampling)

Top-P limits sampling to a group of the most likely tokens whose
cumulative probability reaches a selected threshold.

For example, with `top_p = 0.9`, the model samples from the smallest set
of candidate tokens whose combined probability reaches approximately
90%.

Temperature and top-p both influence sampling. When tuning a model, it
is usually easier to adjust one at a time rather than changing both
simultaneously.

**Further reading:** [Prompt Engineering Guide --- Model
Settings](https://www.promptingguide.ai/introduction/settings)

## 5. Prompt Engineering Patterns

Prompt engineering is the practice of structuring instructions and
context so that a model is more likely to produce the desired output. It
is more than simply asking a question politely.

**Further reading:** [Prompt Engineering Guide ---
Techniques](https://www.promptingguide.ai/techniques)

### 5.1 Zero-Shot Prompting

Zero-shot prompting asks the model to perform a task without giving
examples.

**Prompt:**

``` text
Classify the sentiment of this email as Positive, Negative, or Neutral.

Email: "I hate this service."
Return only the sentiment label.
```

**Expected output:**

``` text
Negative
```

### 5.2 Few-Shot Prompting (In-Context Learning)

Few-shot prompting provides examples in the prompt. The examples
demonstrate the task and the output format without necessarily changing
the model's underlying weights.

**Prompt:**

``` text
Convert each natural-language request into SQL.

Example 1:
Input: Get all users from London
Output: SELECT * FROM users WHERE city = 'London';

Example 2:
Input: Count orders in 2023
Output: SELECT COUNT(*) FROM orders WHERE year = 2023;

Now convert this request:
Input: Show the top 5 products
Output:
```

The model can use the examples to infer the expected format. In a real
application, generated SQL must be validated and executed safely. Prefer
parameterized queries and allow-listing; never execute untrusted
generated SQL blindly.

### 5.3 Chain-of-Thought-Style Tasks

Some reasoning tasks benefit from being broken into explicit steps.
Instead of asking only for an answer, ask the model to provide a concise
explanation, list assumptions, or verify intermediate results.

**Example prompt:**

``` text
Solve the problem carefully.
List the relevant assumptions, show the key calculation steps,
and provide the final answer with a brief verification.
```

This can improve clarity on some tasks, but it does not guarantee
correctness. A model's written explanation is not proof that its answer
is correct. For sensitive or high-impact decisions, verify the result
independently.

## 6. Running LLMs Locally with Ollama

During development, running a model locally can help reduce dependence
on hosted APIs and keep prompts and data on your own machine. Local
execution can be useful for experimentation, privacy-sensitive
development, and avoiding per-request cloud API charges.

However, local models still require suitable hardware, memory, storage,
and maintenance. Downloading model files may also use significant disk
space and bandwidth.

**Ollama:** <https://ollama.com/>

Ollama provides a convenient way to download and run supported models
locally. It uses inference components such as `llama.cpp` for supported
model formats and hardware configurations.

### 6.1 Installation

1.  Download and install Ollama from [ollama.com](https://ollama.com/).
2.  Open a terminal.
3.  Check that the Ollama command is available.

``` bash
ollama --version
```

### 6.2 Download a Model

For example, to download the `llama3` model tag:

``` bash
ollama pull llama3
```

The exact model tag and available variants may change. Check the [Ollama
model library](https://ollama.com/library) for current options and
hardware requirements.

### 6.3 Run a Model

``` bash
ollama run llama3
```

This opens an interactive chat session. You can enter prompts and
receive responses.

To inspect runtime details, including timing and token statistics where
supported, use:

``` bash
ollama run llama3 --verbose
```

### 6.4 Ollama REST API

Ollama normally exposes a local HTTP API at:

``` text
http://localhost:11434
```

You can test text generation using `curl`:

``` bash
curl http://localhost:11434/api/generate -d '{
  "model": "llama3",
  "prompt": "Write a Hello World program in Java",
  "stream": false
}'
```

The `stream: false` setting asks for a single JSON response instead of a
streamed response.

If the request fails, check that Ollama is installed, its service is
running, the model has been pulled, and the requested model tag is
correct.

### 6.5 How Spring AI Connects to Ollama

Spring AI can integrate a Java application with a locally running Ollama
instance. At a high level, the flow looks like this:

``` text
Java Application
       |
       v
Spring Boot + Spring AI
       |
       v
Ollama HTTP API
       |
       v
Local LLM (for example, Llama)
       |
       v
Generated response
       |
       v
Java Application
```

Spring AI helps abstract model interaction behind familiar Spring
application patterns. Your application can send a prompt, configure
model options, and process the response.

For current setup instructions and supported versions, use the official
documentation:

-   [Spring AI Reference
    Documentation](https://docs.spring.io/spring-ai/reference/)
-   [Spring AI --- Ollama
    Chat](https://docs.spring.io/spring-ai/reference/api/chat/ollama-chat.html)

## 7. Key Takeaways for Java Developers

1.  **Deterministic code and probabilistic generation are different.**
    Do not assume an LLM behaves like a normal Java method.
2.  **Transformers use attention.** Attention helps models connect
    relevant information across tokens.
3.  **Tokens affect cost, context, and latency.** Measure token usage
    rather than relying only on word counts.
4.  **Hyperparameters influence output.** Choose temperature and top-p
    based on the task, then test the results.
5.  **Prompt structure matters.** Clear instructions, examples,
    constraints, and output formats can improve consistency.
6.  **Validate model output.** Treat generated content as untrusted
    input, especially when it affects databases, business rules, or
    external systems.
7.  **Ollama enables local experimentation.** Spring AI can connect a
    Spring Boot application to a local model through Ollama's API.

## 8. Quick Revision Questions

1.  What is the main difference between deterministic and probabilistic
    systems?
2.  What role does the attention mechanism play in a Transformer?
3.  What do the parameters in an 8B model represent?
4.  What is a token, and why does token count matter when using an LLM
    API?
5.  What is a context window?
6.  How does temperature influence generated output?
7.  What is the difference between zero-shot and few-shot prompting?
8.  Why should generated SQL be validated before execution?
9.  What is Ollama, and what is its default local API address?
10. How can Spring AI communicate with a locally running Ollama model?

------------------------------------------------------------------------

## Useful Resources

-   [Transformer
    Explainer](https://poloclub.github.io/transformer-explainer/)
-   [Prompt Engineering Guide](https://www.promptingguide.ai/)
-   [Prompt Engineering --- Model
    Settings](https://www.promptingguide.ai/introduction/settings)
-   [Ollama](https://ollama.com/)
-   [Ollama Model Library](https://ollama.com/library)
-   [Spring AI
    Documentation](https://docs.spring.io/spring-ai/reference/)
-   [Spring AI Ollama Chat
    Documentation](https://docs.spring.io/spring-ai/reference/api/chat/ollama-chat.html)
