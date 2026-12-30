## Module 3 Contents

+ [Streaming Interruption](./streaming-interruption.ipynb): The explanation of streaming, how to interrupt the streaming within the flow of the graph.
+ [Breakpoints](./breakpoints.ipynb): Set the breakpoint to interrupt the stream with `__interrupt_before` and continue the breakpoint manually with the manual input in notebook as example. Break the graph execution and continue the excetution after breakpoint.
+ [Edit State Human Feedback](./edit-state-human-feedback.ipynb): Set the breakpoint to interrupt the stream with `__interrupt_before` and updating the state then continue the message stream. This will be use as part of the ReAct agent for gathering more requirements from the user.
+ [Dynamic Breakpoints](./dynamic-breakpoints.ipynb): Set **the breakpoint terms** in the state function to interrupt the running state and match the breakpoint condition before interruption (dynamic breakpoints).
+ [Time Travel](./time-travel.ipynb): Here are the explanation for managing the previous chatbot state messages.
  - **Browsing History**: Get the message history.
  - **Replaying**: Get the specific message from a thread or the message in a thread that assumed as the check point then re-run the selected message. It's more like the reload or retry chat in the LLM chat based app.
  - **Forking**: Get the specific message from a thread or the message in a thread that assumed as the check point then edit the selected message and run it. It's more like edit the message in the LLM chat based app.
+ [Studio](./studio): Runs the [Streaming Interruption](./streaming-interruption.ipynb) and the [Time Travel](./time-travel.ipynb) but not in the notebook and traced with the LangSmith.