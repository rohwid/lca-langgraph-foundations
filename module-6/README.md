## Module 6 Contents

+ [Creating](./creating.ipynb): Deploy the `task_maistro` from previous module.
+ [Memory Schema Profile](./connecting.ipynb): Connect to the Remote Graph with SDK.
  - Connect to the Remote Graph.
  - Perform Runs.
    + **Background Runs**: Create thread and run but don't wait for the finish or wait then join to get the result.
    + **Streaming Runs**: Working with production agents that may take a while to complete.
  - Working with the Threads.
    + Check the Thread state.
    + Copy the Thread.
    + Perform the **Human in the loop** by pick _forking_ method to highlight.
  - Working with the **Across-thread memory** by perform _search_, _add_, and _delete_ items.
+ [Memory Schema Collection](./double-texting.ipynb): The strategy to handle double texting while handle the user input.
  - **Reject**: Reject the last user input.
  - **Enqueue**: Answer both of user input sequentialy.
  - **Interrupt**: Interrupt the current run, but save all the work that has been done so far up to that point.
  - **Rollback**: Interrupt the prior run of the graph, delete it, and start a new run with the double-texted input.
+ [Memory Agent](./assistant.ipynb): Separate ToDo lists in `task_maistro` for different categories of tasks (e.g. personal task and work task) by creating Assistant.