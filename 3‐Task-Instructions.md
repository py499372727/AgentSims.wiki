In this page, we will introduce the instructions for task deployment. Related content has been introduced in our <a href="https://arxiv.org/abs/2308.04026" title="arXiv">arXiv paper</a>, but we will provide some supplements here to help more users. At the same time, our work is still ongoing, and a subsequent version for easier deployment of customized tasks is also under development, so please stay tuned. 

# LLM Deployment
For the choice of LLMs driving agents, 
we provide GPT-4 and GPT-3.5 options by default. 
As introduced in 2‐Deployment instructions, 
you can configure your own API Key.

If you want to test the capabilities of other LLMs, or deploy your own LLMs, please refer to the following guidelines.

We wrapped the caller of LLMs in an agent as the following class: 

```
~/agent/utils/llm.py class LLMCaller
```

It relies on this base class:

```
~/agent/utils/llmExpends/BasicCaller.py
```

So, if you want to deploy other models, you can first refer to BasicCaller.py to write a Caller function, and configure the invocation for your chosen model.

After that, you need to do the following configuration to register your model:

```
~/agent/utils/llm.py
+ from agent.utils.llmExpends.xxx import xxxCaller
  choices = {
+   'xxx': xxxCaller,
  }
```
```
 #Modifying the default model
 ~/agent/agent/mayor.py
    self.caller = LLMCaller("xxx")
 ~/command/auth/login_base.py
    model = "xxx"
```
or
```
 #Adding options when creating agents in client
 ~/config/agent.json
 "models": [
        "gpt-4",
        "gpt-3.5",
+       "xxx"
    ],
 
```

# User Mode
In the User Mode, AgentSims provides an interactive interface in a pixel game style. Researchers can create agents, construct buildings and equipment in a graphical interface, focusing on the rationality of experiment design, free from complex background driving mechanisms. 

## Agent Creation
Users can define agents within the system through an easy-to-use front end. AgentSims provides various protocols for users to create functional agents. Not only basic information like goals and biography, but also options of Memory and Planning Systems. We pre-design a list of memory and planning systems and users can choose their preference from a drop-down menu. 
An agent powered by LLMs with biography and goal can complete tasks autonomously.

## Building Creation
Users can also customize the physical environment by constructing  buildings. Users define a building by choosing a pre-configured building with equipment inside. To be noticed, the equipment in buildings are predefined but can be modified in the Developer Mode.
# Developer Mode
## Agent Design
Developers have the flexibility to create agents tailored for various objectives and assemble diverse agents within a single sandbox for observation. To streamline the process of agent customization, we've abstracted the LLM backbone and distinct support systems into separate classes and function calls, as illustrated below. This empowers developers to personalize an agent by making adjustments to these abstract functions.
## Building and Equipment Design
To customize the physical environment,  developers can design new buildings and equipment by configuring corresponding json files.
A new equipment can be defined by its type, description and a support function.

# Metrics
Coming Soon