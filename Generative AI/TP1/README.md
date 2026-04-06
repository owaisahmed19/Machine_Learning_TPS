# TP1 - LangChain and Mistral Basics

LangChain is a framework that makes it easier to build applications on top of large language models. Instead of writing raw API calls, it gives you reusable components like prompt templates, chains, and output parsers. Mistral AI is a French company that provides competitive open-weight and API-accessible language models. In this lab I used `mistral-small-latest` through the `langchain-mistralai` integration.

The lab covered the core workflow: setting up the API key from an environment variable, sending messages using `HumanMessage` and `SystemMessage`, and reading back the response content along with usage metadata. I also explored how temperature affects model output — lower values produce more predictable answers while higher values introduce more variety and creativity.

In the later exercises I built prompt templates using `ChatPromptTemplate`, chained them with the model using the `|` operator, and experimented with structured JSON output by embedding formatting instructions in the system prompt. The final exercise compared token usage and cost across three queries of different complexity, giving a practical sense of how prompt length and response verbosity both affect cost.
