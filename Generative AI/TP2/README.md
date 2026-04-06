# TP2 - Structured Outputs with Pydantic

When working with language models in production, getting free-form text back is often not enough. You usually need the response to fit a specific shape so you can use it in your application — a boolean, a score, a list of steps, or a translation object. Pydantic is a Python library that lets you define data classes with strict type annotations and validation rules. LangChain's `with_structured_output` method uses these schemas to instruct the model to return data in the right format.

In this lab I built progressively more complex schemas. I started with a simple `Answer` class that forces a boolean response, then moved on to an enum-based action selector, a tone scorer with integer constraints (1 to 5), and a translation schema that captures both source and target language. The most involved schema was `MathReponse`, which required the model to produce a list of typed reasoning steps along with a final numeric answer and a self-verification field.

The key takeaway is that structured outputs remove the need to manually parse LLM responses. You define what you expect, and LangChain + Pydantic handle the validation. This makes LLM-powered pipelines much more robust, especially when the output feeds into downstream code that expects typed data.
