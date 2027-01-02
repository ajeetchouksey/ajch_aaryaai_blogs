---
title: Move the Model With the Agent, or Migrate Your Foundry Agent Twice
date: 2027-01-02
tags: [microsoft-foundry, foundry-agent-service, agent-migration, responses-api, ai-architecture]
category: Azure
---

> **DRAFT, for Ajeet: who is this for, in your words?** Two or three sentences on an agent you run or have seen that still uses threads and runs, and what made you look at this. If there isn't one, delete this box and the article starts at the next paragraph.

Microsoft retires classic Foundry agents on **31 March 2027**. If your code calls `create_agent()`, threads and runs, it is on that list, and [Microsoft's migration guide](https://learn.microsoft.com/azure/foundry/agents/how-to/migrate) shows how to rewrite it.

The samples in that guide use `gpt-4.1`. That model [retires on 14 April 2027](https://learn.microsoft.com/azure/foundry/openai/concepts/model-retirement-schedule), two weeks after the agents do. Copy the samples as they are and you will be testing the same agent again in April.

This guide does both moves in one pass. It covers what to check first, the Python code, the history you would otherwise lose, and the point where a person decides to switch.

*Dates and product details were read on Microsoft Learn on 2 January 2027. The code was checked against `azure-ai-projects` 2.12.1 and `azure-ai-agents` 1.1.0 with simulated service replies. It has not yet run in a live Foundry project. This article was drafted with AI.*

> **DRAFT, for Ajeet: run the code in your own project, then replace the paragraph above** with what you ran, in which region, on which model, and "checked by Ajeet Chouksey" with the date.

## Which date applies to you

| What you use | Ends | Where it goes |
| --- | --- | --- |
| [Azure OpenAI Assistants API](https://learn.microsoft.com/azure/foundry-classic/openai/how-to/assistant) (`beta.assistants`) | 26 August 2026, already past | New Foundry agents |
| [Foundry workflows](https://learn.microsoft.com/azure/foundry/agents/concepts/workflow) (the visual designer) | 1 December 2026, already past | Microsoft Agent Framework, Logic Apps or agent-to-agent calls |
| [Classic Foundry agents](https://learn.microsoft.com/azure/foundry-classic/agents/quickstart) (`create_agent()`, threads, runs) | 31 March 2027 | New Foundry agents, this guide |
| `gpt-4o` (August and November 2024 versions), `gpt-4o-mini`, `gpt-4.1`, `gpt-4.1-mini`, `gpt-4.1-nano` | 14 April 2027 | A model you choose in step 2 |
| [Prompt flow](https://learn.microsoft.com/azure/foundry-classic/how-to/prompt-flow-migration-overview) | 20 April 2027 | Microsoft Agent Framework |

The oldest `gpt-4o`, version 2024-05-13, goes sooner: 14 January 2027. Microsoft upgrades its Global Standard and Data Zone Standard deployments to `gpt-5.1` by itself. Provisioned deployments you move yourself.

One trap in the older pages: the classic [Connected Agents page](https://learn.microsoft.com/azure/foundry-classic/agents/how-to/connected-agents) still suggests moving to workflows. Workflows have already been retired, so don't build on them.

## Step 1: List what you have, and save the history

Start with an inventory. You need each agent's model and tools for step 2, and you need the old conversations out before the old service goes.

Microsoft's guide says its [migration tool](https://aka.ms/agent/migrate/tool) converts code but doesn't move past runs, threads or messages, and that the old data stays reachable only through the old API. Plan as if that access ends on 31 March.

This script reads and never changes anything in Foundry. It writes two files:

```python
# pip install azure-ai-agents azure-identity
import json, os
from azure.ai.agents import AgentsClient
from azure.identity import DefaultAzureCredential

classic = AgentsClient(
    endpoint=os.environ["PROJECT_ENDPOINT"],
    credential=DefaultAzureCredential(),
)

with open("classic-agents.jsonl", "w") as out:
    for agent in classic.list_agents():
        out.write(json.dumps(agent.as_dict()) + "\n")
        tools = [tool["type"] for tool in agent.tools]
        print(agent.name, agent.id, agent.model, tools)

with open("classic-messages.jsonl", "w") as out:
    for thread in classic.threads.list():
        for message in classic.messages.list(thread_id=thread.id, order="asc"):
            out.write(json.dumps(message.as_dict()) + "\n")
```

The older package, `azure-ai-agents`, can be installed next to the new one, so you don't need a separate environment for it.

Three things to know before you run it:

- The files contain whatever your users typed. Store them under the same rules as your production data.
- The script saves messages. It doesn't download attached files, run steps or vector stores.
- If your threads belong to users, save your own table of which thread belongs to whom. The export doesn't know.

If your agents live in a hub-based project, the new portal [won't show that project](https://learn.microsoft.com/azure/foundry/how-to/navigate-from-classic). You need a [Foundry project](https://learn.microsoft.com/azure/foundry-classic/how-to/migrate-project) first.

## Step 2: Choose tools and model together

Two tools have no direct replacement in the [new service](https://learn.microsoft.com/azure/foundry/agents/how-to/migrate#agent-tool-availability):

- **Connected Agents.** Microsoft suggests the agent-to-agent (A2A) tool.
- **Deep Research.** Microsoft suggests a deep research model with web search. Check the model first: `o3-deep-research` is listed as retired since 19 November 2026.

The other classic tools are there, including Code Interpreter, File Search, functions, OpenAPI, Azure Functions and Bing grounding. Fabric, SharePoint and Bing Custom Search are still in preview.

Then pick the model, and here the documentation needs reading twice. Whether a tool works depends on the [region and the model](https://learn.microsoft.com/azure/foundry/agents/concepts/limits-quotas-regions#tool-support-by-region-and-model). For an agent that calls your own functions, Microsoft's pages say this today:

| Model | Retires | Functions, in the tool table |
| --- | --- | --- |
| `gpt-5` | 9 February 2027 | Yes |
| `gpt-5.2` | 8 June 2027 | Yes |
| `gpt-5.1` | 13 July 2027 | Yes |
| `gpt-5-mini` | 13 July 2027 | No |
| `gpt-5.4`, `gpt-5.4-mini` | September 2027 | No |
| `gpt-6-luna` | 11 March 2028 | Not in the table |

`gpt-6-luna` is the replacement Microsoft names for most of the April models. It has the latest date here and no row in the tool table. That could simply mean the table is behind, so don't rule a model in or out from it. Deploy your candidate, run one real tool call through it, and believe that result.

Region matters too. The same page lists no function support in Brazil South, North Central US, South Central US and West US, and no file search in Brazil South and Italy North.

> **DRAFT, for Ajeet: which model did the tool call work on for you?** One line with the model, the region and the result would be worth more to readers than the table.

## Step 3: Create the agent as a version

`create_agent()` was removed in `azure-ai-projects` 2.0. That also means an unpinned upgrade can break your current code today, so pin the version you run in production while you work on this.

The new call is `create_version()`. An agent now has a name and a version number instead of an `asst_...` ID. Calling it again with a changed definition gives you a new version, which is your way back if the change is bad.

```python
# pip install "azure-ai-projects>=2.3.0" azure-identity
import os
from azure.ai.projects import AIProjectClient
from azure.ai.projects.models import (
    FunctionTool,
    PromptAgentDefinition,
    StructuredInputDefinition,
)
from azure.identity import DefaultAzureCredential

project = AIProjectClient(
    endpoint=os.environ["PROJECT_ENDPOINT"],
    credential=DefaultAzureCredential(),
)

order_status = FunctionTool(
    name="get_order_status",
    description="Look up the delivery status of one order.",
    parameters={
        "type": "object",
        "properties": {"order_id": {"type": "string"}},
        "required": ["order_id"],
        "additionalProperties": False,
    },
    strict=True,
)

agent = project.agents.create_version(
    agent_name="order-helper",
    definition=PromptAgentDefinition(
        model=os.environ["MODEL_DEPLOYMENT"],
        instructions=(
            "You answer questions about orders. "
            "The customer's plan is {{plan}}."
        ),
        tools=[order_status],
        structured_inputs={
            "plan": StructuredInputDefinition(
                description="The customer's plan",
                required=True,
                schema={"type": "string"},
            ),
        },
    ),
)
print(agent.name, agent.version)
```

The `{{plan}}` part replaces `additional_instructions`. In the classic API you could add a line such as "this customer has a premium plan" to each run. In Microsoft's before-and-after sample that line becomes the user's message. The model then reads your instruction as something the user said, and a user can type the same sentence.

[Structured inputs](https://learn.microsoft.com/azure/foundry/agents/how-to/structured-inputs) keep it in the instructions. You define a placeholder once and send the value with each call. Microsoft warns against putting secrets in them, because logs and traces can record the values. A value typed by a user is still user text, so fill placeholders from your own system.

## Step 4: Replace the run loop

Threads become conversations. Runs become responses, and a normal response comes back without polling.

Function calls change the most. If you used `create_and_process()` with automatic function calls, the SDK ran your functions for you. Now [your code does it](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/function-calling): read the function calls, run them, send the results back, and repeat until the agent answers.

```python
import json

openai = project.get_openai_client()
conversation = openai.conversations.create()

MAX_TOOL_ROUNDS = 5


def get_order_status(order_id):
    return {"order_id": order_id, "status": "shipped"}  # call your real system here


FUNCTIONS = {"get_order_status": get_order_status}


def ask(user_input, plan):
    next_input = user_input
    for _ in range(MAX_TOOL_ROUNDS):
        response = openai.responses.create(
            conversation=conversation.id,
            input=next_input,
            extra_body={
                "agent_reference": {"name": agent.name, "type": "agent_reference"},
                "structured_inputs": {"plan": plan},
            },
        )
        calls = [item for item in response.output if item.type == "function_call"]
        if not calls:
            return response.output_text
        next_input = [
            {
                "type": "function_call_output",
                "call_id": call.call_id,
                "output": json.dumps(FUNCTIONS[call.name](**json.loads(call.arguments))),
            }
            for call in calls
        ]
    raise RuntimeError("The agent kept calling tools. Stop and look at the conversation.")


print(ask("Where is order 1042?", plan="premium"))
```

This continues from the previous script. Keep the limit on rounds: a model that keeps asking for tools would otherwise keep spending. Microsoft expires a run ten minutes after it starts, counting all your function calls together, so give slow functions their own timeout.

If a function changes something, such as issuing a refund, this loop is where you stop and ask a person. You own the code between the request and the action now.

## Step 5: Decide what happens to old conversations

New conversations start empty. In the basic setup, Microsoft [deletes conversations and responses after 60 days](https://learn.microsoft.com/azure/foundry/agents/concepts/limits-quotas-regions#where-agent-service-stores-your-data), and a request for an expired one returns `404`. In the standard setup the data sits in your own Cosmos DB with the same 60 days as the default, and you can change it.

So for users who come back, choose one:

- **Start fresh** and tell them. Good enough for most support and search agents.
- **Carry a summary** of the old thread into the first message of the new conversation.
- **Keep the history yourself**, in your own database, if people expect to find it after 60 days.

On the standard setup, also check Cosmos DB before you create the first new agent. The new service uses [different containers](https://learn.microsoft.com/azure/foundry/agents/concepts/standard-agent-setup) and needs throughput for them.

## Step 6: Compare the two, then let a person switch

Until 31 March both versions can run, which is the best test you will get. Take 20 to 50 real questions from the export and put them through both agents. Compare these:

1. Did it call the same tools with the same arguments?
2. Is the answer right? Have someone who knows the subject read them.
3. Does a follow-up question still use the earlier answer?
4. What happens when a function fails, or takes too long?
5. What did it cost, and how long did it take?

Expect differences, because you changed the model as well. That is the price of doing it in one pass, and it's why a person reads the answers. If you need to know which change caused a difference, run the new agent on the old model too while it is still available.

Then name the person who decides. Put the switch behind a setting, move a small share of traffic, and keep the classic agent running until they say so. New agents [get their own identity](https://learn.microsoft.com/azure/foundry/agents/how-to/migrate-agent-applications), so if a tool signs in as the agent, give that identity its roles before you move anyone.

> **DRAFT, for Ajeet: what did your comparison show?** The number of questions, what differed, and whether you would switch. Leave this out if you haven't run it.

## A calendar that leaves room

- **By the end of January:** inventory and export done, model and region chosen, one real tool call working.
- **By the end of February:** the new agent answers your question set, and someone has read the answers.
- **By mid-March:** all traffic moved, one last export, classic agent idle but still there.
- **31 March:** nothing of yours should notice.

These dates are our suggestion. Only 31 March and 14 April are Microsoft's.

## Key takeaways

- Change the agent and the model in the same project. The dates are two weeks apart.
- Export threads before 31 March. The migration tool moves code, and the history stays behind.
- Put per-user instructions in structured inputs, not in the user's message.
- Test your own tool on your own model. The documentation doesn't settle it.
- New conversations last 60 days unless you store them yourself.

Something here doesn't match what you see in your project? [Tell us on GitHub](https://github.com/ajeetchouksey/ajch_aaryaai_blogs/issues) and we'll correct it with a date.
