# Role Based AI Software Development
A repository with multiple role-based AI architectures, made for software development. Each architecture is made to follow a specific development flow.

The repository contains **two** role-base AI architectures. 
They are made to be used in Cursor IDE so they use MDC rules, but since it is just text it is easy to change the file extension to MD and use them in any other environment that supports rules. 

## Architectures

Each architecture can be found in a directory inside of the root of the repo. 
Each pipeline contains roles that are interpreted by an agent, some roles are reused in the architectures.
Feel free to remove or add any necessary roles for your specific case.
Furthermore, theses pipelines can and should be complemented with SKILLS so that the agent works with the technologies you are using.

### Kanban pipeline for web development

A continuous agent pipeline. The Product Owner writes user stories with Gherkin criteria. A Flow Manager keeps a board, replenishes READY, and pulls one story at a time. That story then moves through the layers it needs: database, backend, frontend, documentation, and QA. After you approve it, the next story is pulled.

Working with it feels like a steady queue. You approve stories onto the board, then watch one item move from READY to DONE. Priority, dependencies, and the WIP limit of 1 decide what comes next.

### Sprint pipeline for web development

A sprint-batched agent pipeline. The Product Owner writes user stories, a Business Analyst turns them into use cases, and a diagrammer produces UML. You then give sprint goals, and a Sprint Planner selects the stories for that sprint. Each selected story moves through the same build layers, one at a time, with QA and your approval. When the sprint plan is empty, you set the next goals.

Working with it feels like a planned batch. You first choose requirements, then choose a sprint goal, then close the selected stories one by one. The flow is: plan a sprint, deliver its stories, then plan the next sprint.

### Comparison

| Pipeline | Continuous flow | Sprint batches | Board and WIP limit | Pull by priority | Use cases and UML | One story at a time | User approval gates | Shared build layers |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Kanban | ✓ | ✗ | ✓ | ✓ | ✗ | ✓ | ✓ | ✓ |
| Sprint | ✗ | ✓ | ✗ | ✗ | ✓ | ✓ | ✓ | ✓ |
