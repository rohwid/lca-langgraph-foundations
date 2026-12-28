## Module 1 Contents

+ [Simple Graph](./simple-graph.ipynb): Contruct (State, Nodes, and Edges) and invoke the graph.
+ [Chain](./chain.ipynb): 
  - Contruct and explain the LLM chain components (Messages, Chat Models, Tools).
  - Built the reducer with `add_messages` and compare with the built in reducer with `MessagesState`.
  - Invoke the LLM chain or graph.
+ [Router](./router.ipynb): Add router with build-in function to decide the next branch, which is `Tools` or `END`.
+ [Agent](./agent.ipynb): Add router with build-in function to decide the next branch to build an Agent, which is `Tools` then return to `Assistant` or `END`.
+ [Agent Memory](./agent-memory.ipynb): Apply the Memory and the Thread to the Agent.
+ [Deployment](./deployment.ipynb) & [Studio](./studio): Skipped. We check the graph in this module but didn't deploy the graph.