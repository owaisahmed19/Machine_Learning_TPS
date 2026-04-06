# TP4 - LangChain Agents

An agent is an LLM that can decide what to do next instead of just responding to a single prompt. Instead of a fixed chain of steps, the agent reasons about the task, picks a tool to call, observes the result, and then decides whether it needs another tool or is ready to answer. This loop is called ReAct — short for Reasoning and Acting — and it's a standard way to let models solve problems that require multiple steps or external data.

In this lab I worked with two types of tools: pre-built tools from LangChain Community (Wikipedia and ArXiv) and custom tools I defined ourselves using the `@tool` decorator. The math tools (multiply, add, exponentiate) are simple Python functions that the LLM can call when it needs to do arithmetic. The `log_to_file` tool shows that a tool can have side effects — it writes to disk every time the agent uses it.

The final exercise combined Wikipedia lookup, arithmetic, and logging in a single agent query. Watching the agent trace in verbose mode makes the ReAct loop clear: the model first reasons about what information it needs, calls the right tool, reads the observation, and repeats until it has enough to write the final answer. This pattern scales to much more complex workflows — search, code execution, database queries, API calls — all within the same agent loop.
