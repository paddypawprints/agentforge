![Agentforge banner](public/banner.jpeg)

# Agentforge

Ever used a chatbot and wondered what is happening behind the scenes?

**Agentforge is a hands-on playground for learning how AI agents work.**

The playground runs in your browser, and your session isn't saved. Watch the
interactions between the agent and the large language model, from the prompts
to the model's responses and tool calls. Change the prompts and agent settings,
then see what happens. Connect to a model via an API (tested with the OpenAI
API) or run a local model with Ollama. Model calls require the local dev server.

**Check it out. Play around. Break things.**

The starter agent is an HR chatbot and HR assistant, ready to answer benefits,
salary, and retirement questions.

Learning on your own? Explore at your own pace. Teaching a class or running a
workshop? Use and adapt the [demo walkthrough](demo.md) to guide your group.

**[Try the live sandbox](https://paddypawprints.github.io/agentforge/)** |
**[Explore the walkthrough](demo.md)** |
**[View the source](https://github.com/paddypawprints/agentforge)**

---

## What you can explore

What happens when an assistant needs more than a single answer? Agentforge lets
you experiment with the pieces that make an agent useful:

- **Models:** Connect to an API or try a local model with Ollama.
- **Memory:** Give the assistant context from earlier messages in your session.
- **Grounding:** Give it a document to refer to, starting with an HR benefits policy.
- **Tools:** Let it look up benefits, salary, or retirement information, or connect
  to a public Model Context Protocol (MCP) server.
- **Prompts:** Change the instructions for the chatbot and each part of the agent.

Try **Chatbot** mode for a conversation, then switch to **Agent Loop** to see
how an agent can plan tasks, work through them, and summarize the results.
The session trace shows the exchanges along the way.

---

## Install and run

For model calls and public MCP servers, run the app locally:

```bash
git clone https://github.com/paddypawprints/agentforge.git
cd agentforge
npm install
npm run dev
```

Open `http://localhost:3000/agentforge/`.

### Choose a model

**Local model:** [Install Ollama](https://ollama.com/download), leave it
running, and pull the default model:

```bash
ollama pull qwen3.5:9b
```

On the model card, select Ollama and set reasoning effort to **none** for this
model. Low, medium, and high enable thinking, which can make a call take a long
time.

**API model:** Select OpenAI on the model card and enter your model name, base
URL, and API key if your provider requires one. The OpenAI API has been tested.
You can also edit the model name and Ollama URL when using a local model. The
API key is masked and is not copied into the trace.

The [live sandbox](https://paddypawprints.github.io/agentforge/) is a static
preview: you can explore the interface and in-page salary and retirement tools,
but model calls and public MCP servers require the local dev server. See the
[demo walkthrough](demo.md) for a guided session.

---

## Find your way around

The **Concepts** column contains the controls you can experiment with:

| Card | What it controls |
|---|---|
| Architecture | A diagram of how the agent works. |
| Data | The sample benefits, salary, and retirement information. |
| Model | Ollama or OpenAI, model name, base URL, temperature, and reasoning effort. |
| Mode | None, Chatbot, or Agent Loop. |
| Memory | Conversation history. On by default. |
| Grounding | The policy document. Off by default. |
| Embedded tool | Benefits lookup. Off by default; you can also try it manually. |
| MCP | In-page salary and retirement tools, plus public servers. Off by default. |
| Templates | Placeholders you can use in prompts. |

The **Session** column is where you send messages and inspect the trace. Select
a step to see the details of an exchange. **NEW SESSION** clears the trace and
memory and reconnects to selected MCP servers. **EXPORT SESSION** copies the
trace as JSON.

## Customize prompts

You can edit the instructions for the chatbot, agent, planner, worker, and
summarizer. Placeholders let you include things like the current message,
conversation history, and available tools. Open **Templates** in the app to
explore them, or expand the reference below for more detail.

<details>
<summary>Prompt placeholders and workflow details</summary>

Prompts use editable JSON roles. A section such as `{{#mcp}}` … `{{/mcp}}`
wraps a whole role; the role is omitted when that tag is empty.

| Tag | Inserts |
|---|---|
| `{{user}}` | The message just sent. |
| `{{memory}}` | Stored turns, oldest first. The memory role content stays exactly `{{memory}}`. |
| `{{grounding}}` | The policy document, when grounding is on. |
| `{{tool}}` | The embedded tool as JSON, when that switch is on. |
| `{{mcp}}` | The session-start catalog: name, description, and parameters, keyed by server name, with the transport. |
| `{{mcp-helper}}` | The helper note typed on each selected server, keyed by the same server name. Blank notes are left out. |
| `{{task}}` | The current planner step: `{ "instruction", "tools" }`. |
| `{{task-history}}` | Finished steps in this workflow, including each result. |
| `{{retry}}` | Why the previous steps were not accepted. |
| `{{last-pass}}` | Present on the summarizer’s last pass. |
| `{{plan}}` | The plan text. |

`{{#tools}}` on the worker is not a message. It builds the tools array for that call.

The helper is local. It does not change the catalog the server returned. `{{mcp}}` and `{{mcp-helper}}` share the server’s NAME, so a note under `retirement-buddy` lines up with the `retirement-buddy` entry in the catalog.

In Agent Loop mode, the agent answers directly or chooses a workflow. The
planner lists tasks and their permitted tools, the worker carries them out, and
the summarizer writes a reply or asks for another pass. The app fills the
placeholders in the prompts.

</details>

## Sample data and tools

Agentforge includes sample employee data and tools for exploring HR questions.
The salary and retirement MCP servers run in the page. You can also add a
public MCP server over Streamable HTTP when running the dev server.

<details>
<summary>Sample tools and MCP details</summary>

At session start, and when MCP is turned on or a server is added or removed,
the app sends `initialize`, then `tools/list`, to each selected server.

| Server | Where it runs | Tools |
|---|---|---|
| salary | In the page | `employee_lookup` returns only an employee id. `salary_lookup` returns base pay, bonus percent, and band. |
| retirement | In the page | `retirement_lookup` returns current age, plan, contribution, match, and vested balance. |
| A public server | Streamable HTTP through the dev server | Whatever that server lists. |

Employees are EMP001–EMP004: Alice Johnson, Bob Smith, Carol Davis, David Wilson. Bob is EMP002, age 34, base pay 98000, bonus 8%, band L3, 401(k) contribution 4%, vested balance 31000.

The embedded tool reads a separate benefits table: health, dental, vision, retirement match, PTO, and wellness stipend.

Stdio is named and not used. The browser cannot start a process.

</details>

<details>
<summary>Where the code lives</summary>

| File | What it holds |
|---|---|
| [`src/App.tsx`](src/App.tsx) | The screen and the session. |
| [`src/services/orchestrator.ts`](src/services/orchestrator.ts) | The prompts and the agent loop. |
| [`src/services/templates.ts`](src/services/templates.ts) | The tags. |
| [`src/services/promptStructure.ts`](src/services/promptStructure.ts) | Compiling roles, and the worker tools array. |
| [`src/services/memory.ts`](src/services/memory.ts) | The stored turns. |
| [`src/services/mcp.ts`](src/services/mcp.ts) | Discovery, the in-page transport, and the public proxy. |
| [`src/services/hrServers.ts`](src/services/hrServers.ts) | The salary and retirement tables and tools. |
| [`src/services/tools.ts`](src/services/tools.ts) | `benefits_lookup`. |

</details>

---

## Deploy

Fork the repo, set Pages to GitHub Actions, and push to `main`. The workflow publishes `dist`. The address is `https://<username>.github.io/agentforge/`.

That copy can show the in-page salary and retirement tools. Model calls and public MCP servers need the dev server.

---

## License
[Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). See [LICENSE](LICENSE).

## Contributing

We welcome contributions and pull requests! See [CONTRIBUTING.md](CONTRIBUTING.md)
and [DCO.md](DCO.md) before submitting changes.

---

<img src="public/rx-m-cnaitc-lockup.webp" alt="RX-M and Cloud Native AI Training Center" width="300">
