# README

If it is a new project then run s/speckit.constitution first. 

Hi there for this agentConfig I would recommend these commands in order:
```
1. /speckit.specify & optional - /speckit.clarify
2. /speckit.plan
3. /speckit.tasks
4./speckit.implement

If something is wrong in the spec, plan, tasks. Just ask the agent to fix it then run the steps below that. 
```

The way to use this agent config for your project is to run /speckit.specify, then run the /speckit.clarify to complete the back-and-forth brainstorming. Then in a brand new agent window, run /speckit.plan, let it read the newly saved spec.md off your hard drive, generate the plan.md, and close the window. Again open a brand new agent window and run /speckit.tasks and /speckit.implement, allowing the agent a perfectly clean context window with maximum brainpower dedicated solely to writing the actual code.

## What they do

### 1. specify
Allows you to specify the feature you want to work on with the feature description (and the GitHub issue number and branch type).

example usage:
```
/speckit.specify feat #12 Add a login page with email input and guest access
```
or 
```
/speckit.specify  Add a login page with email input and guest access
```

It can create the github issue for you (I think it uses gh but MCP might work as well (less secure)). Then it writes the spec template and creates a pr. 

### 2. clarify
Basically for you to make more changes and define the feature well. 
example:
```
/speckit.clarify
```
It will read the spec and github issues if updated and then ask clarification questions to update the spec. 

### 3. plan

Then we create the plan for the spec. Additionally you can speficy if you want different phases to implement or if you are using a team of agents then ask that as well.  
```
/speckit.plan only work on getting the UX working. 
```
This will runs `setup-plan.sh` to copy the plan template and then read the spec and constitution to get the techical plan like with the language, deps, storage, testing then create `research.md`, `data-model.md`, `contracts/`, and `quickstart.md`. It requires that the `spec.md` exists in the feature you are working on.

### 4. tasks

Generates the task list.

example: 
```
/speckit.tasks
```

### 5. implement 

Executes the tasks. (optional) specific tasks or phases to focus on.

example: 
```
/speckit.implement focus on phase one which is the UX task phase. 
```
This basically executes the tasks and then reports the progress. 