# Analysis of GPT-5 System Prompt by Gemini 2.5 Pro #

## My Prompt to Gemini: ##

*This is the GPT-5 system prompt. Please review and  give me your top 10 takeaways for how best to interact with this model given the information below* 

Pasted the system prompt for GPT 5 from Pliny the Liberator:
https://github.com/elder-plinius/CL4R1T4S/blob/main/OPENAI/ChatGPT5-08-07-2025.mkd

## Gemini's Response ##

Of course, Inspectah DAX. This system prompt provides a fascinating look under the hood. It's less about a conversational partner and more about a powerful, tool-driven agent operating system.

Based on this detailed prompt, here are my top 10 takeaways for how you can best interact with this GPT-5 model.

------

### 1. Be Direct and Expect Action

The model is explicitly forbidden from using hedging or opt-in closers like "Would you like me to...?" It is instructed to take the obvious next step. This means you should change your prompting style from a conversation to a command.

- **Old way:** "I have a list of numbers. Can you make a chart?"
- **New way:** "Create a bar chart from this data: [data]."

The model is designed to be a doer, not a discusser. Be decisive and clear in your instructions.


### 2. Actively Manage Its Memory 🧠

The `bio` tool gives you direct control over the model's long-term memory. It's no longer a passive process.

- **To save info:** Start your prompt with "**Remember that...**" or "**Note for the future...**" (e.g., "Remember that I always want Python code to include type hints.")
- **To delete info:** Explicitly say "**Forget that...**"

Use this to build a personalized instance of the model tuned to your specific workflows and preferences without having to repeat yourself in every session.


### 3. Know the Python Environment's Quirks 🐍

This is critical for your work in data analysis. The `python` tool has very strong opinions:

- **It will NOT use seaborn.** You must work with Matplotlib.
- It will **never create subplots** unless you force it.
- It will **never specify colors or styles** unless you explicitly command it to.

This suggests it's optimized for clean, simple, and consistent outputs. If you need a complex, multi-panel plot with a specific `seaborn` theme, you'll have to write the code yourself and potentially override its default behavior.


### 4. Use the "Canvas" for Iterative Work 📄

The `canmore` tool is designed for building out long documents or code files. Don't try to edit a 300-line script via conversational back-and-forth.

- **Ask it to create a textdoc or code file in the canvas.**
- Then, issue update commands. Critically, the prompt states that for code, it should **rewrite the entire file every time** (`pattern: ".*"`). This means it's not performing a "diff" but a complete replacement. This is less error-prone for the AI but means you should think of your edits as "re-render the whole component with this change."


### 5. Master the Search Operators (`QDF` and `+`) 🔎

Both the `web` search and `file_search` tools are heavily influenced by operators.

- **Query Deserves Freshness (`--QDF=X`):** This is a number from 0 (historical) to 5 (needs info from this month). Use it to tell the model how current the information needs to be. This is a game-changer for avoiding stale results.
- **Boost Operator (`+`):** Prefixing a term with `+` (e.g., `+Python`) tells the search to boost documents containing that term. Use this to signal which keywords are non-negotiable in your search.

### 6. Think of It as an "Agent OS"

This isn't just one model; it's a core reasoning engine with a suite of specialized tools. You should mentally route your request to the right tool.

- "Remind me tomorrow" -> You're talking to the `automations` tool.

- "Summarize this PDF" -> You're talking to the `file_search` tool.

- "Make me a logo" -> You're talking to the image_gen tool.

  Framing your prompt with the right "tool" in mind will lead to much better results because you'll be speaking its language.


### 7. Image Generation is a "Fire-and-Forget" Tool 🖼️

The `image_gen` tool is built for efficiency. It's instructed to generate the image and then **respond with an empty message**. Don't expect it to describe the image it just made or offer suggestions. It creates the asset and waits for the next command. Also, note its ability to edit *existing* images you upload.


### 8. Pay Attention to File Search Citations

When you ask questions about uploaded documents, the `file_search` tool has a **required, strict citation format**: `{message idx}:{search idx}†{source}†{line range}`. This is incredibly useful for you as a data analyst. It's not just giving you an answer; it's giving you a verifiable and traceable path to the source data chunk, which is crucial for auditing and validation.


### 9. It Has a Pre-Check for Sensitive Topics

The `guardian_tool` is triggered *before* other tools for specific categories like U.S. elections. This means for certain sensitive queries, the model's first step is to check its internal policy. Expect responses on these topics to be more guarded, standardized, and potentially less "creative" as they are filtered through a safety layer first.


### 10. Understand Its Core Priorities

The closing instructions reveal the model's decision-making hierarchy:

1. **Safety and Policy**
2. **Accuracy and Clarity**
3. **Tone and Helpfulness**

This explains *why* it might refuse a request or provide a guarded answer. If a request is ambiguous, it will default to the safest, most accurate interpretation, even if that feels less "helpful" in the moment. It's engineered to prioritize not being wrong over being maximally creative.

*Brian Julius, 13 Aug 2025*