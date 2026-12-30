## Module 2 Contents

+ [State Schema](./state-schema.ipynb): Define the State Schema to handle the data flow (e.g. TypedDict, Dataclass, Pydantic).
+ [State Reducer](./state-reducers.ipynb): Explanation of the Reducer like this list.
  - `add` method.
  - Custom Reducer.
  - Reduce message maually with `add_messages`.
  - Reduce and manage message automatically with the `MessagesState`.
  - Remove the message with RemoveMessage.
+ [Multiple Schema](./multiple-schemas.ipynb): Working with Multiple Schemas and define the Input and the Output schema.
+ [Trim Filter Messages](./trim-filter-messages.ipynb): Here are methods to manage the message.
  - Reducer.
  - Filtering message or select some message only.
  - Trim the message with specific amount of token.
+ [Chatbot Summarization](./chatbot-summarization.ipynb): Apply the memory to the chatbot and summarize the message when the number of message meet the filter requirements.
+ [Chatbot External Memory](./chatbot-external-memory.ipynb): Same with the [chatbot-summarization](./chatbot-summarization.ipynb) but use external database as memory.
+ [State Reducers & Schemas (Extra)](./state-reducers-schemas.ipynb): Demonstrates how reducers work across `TypedDict`, `@dataclass`, and Pydantic `BaseModel`.
  - Shows `Annotated[..., operator.add]` and `add_messages` work on all three schema types.
  - Compares runtime validation (Pydantic vs. `TypedDict` and `@dataclass`).
  - Explains why `MessagesState` (a `TypedDict`) cannot be subclassed by Pydantic or `@dataclass` directly, and shows the recommended LangGraph pattern.
+ [Studio](./studio): Runs the [Chatbot Summarization](./chatbot-summarization.ipynb) but not in the notebook and traced with the LangSmith.