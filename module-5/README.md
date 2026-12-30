## Module 5 Contents

+ [Memory Store](./memory_store.ipynb): 
  - Explain the `InMemoryStore` as the way to store and retrieve information **_across threads_** in LangGraph.
  - Compare with the `MemorySaver` when store and retreive information in a thread.
+ [Memory Schema Profile](./memory_schema_profile.ipynb): The main goal is to store the chat in memory as structured data or user profile.
  - But if we process the data from scratch it will become ineficient.
  - The solution is with [TrustCall](https://github.com/hinthornw/trustcall) and set the data structure as tool.
  - Then we try to create chatbot with with [TrustCall](https://github.com/hinthornw/trustcall) to store the message with data structure.
+ [Memory Schema Collection](./memory_schema_collection.ipynb): Store memory into collections rather than structured data of the user profile.
+ [Memory Agent](./memory_agent.ipynb): Build an agent with longterm memory.
  - Build an agent with long-term memory.
  - The project is `task_mAIstro`, will help us manage a ToDo list.
  - The `task_mAIstro` will decide to save either to user profile or a collection of ToDo items.
  - Use a custom class named `Spy` to get the executed tools then extract the tool info with `extract_tool_info` to collect the data inside tools execution.
  - Manage the procedural memory.
  - Allows the user to update their preferences (profile and instruction) for creating ToDo items.
+ [Studio](./studio): Runs [Memory Store](./memory_store.ipynb), [Memory Schema Profile](./memory_schema_profile.ipynb), [Memory Schema Collection](./memory_schema_collection.ipynb), and [Memory Agent](./memory_agent.ipynb) in LangGraph Studio (traced with LangSmith).
  - Unlike the notebooks, the `studio/` graphs compile without `MemorySaver` or `InMemoryStore` because the LangGraph API server manages persistence automatically and injects its own checkpointer and `BaseStore` at runtime (stored in `.langgraph_api/` locally or Postgres in deployment).