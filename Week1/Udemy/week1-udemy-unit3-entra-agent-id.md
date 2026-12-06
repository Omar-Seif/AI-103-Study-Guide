# Udemy Unit 3: Entra Agent ID, Agent Identity Deep Dive (+ Lab 2)

**Exam:** AI-103 · **Plan position:** Week 1, Course · **Sources:** Udemy Unit 3 slides (16), the governance slides from Unit 2, and the Lab 2 code summary (Agent Deployment).
**Goal of this file:** how agents authenticate and get permissions, the governance around agent identities, and how Lab 2 registers and calls a Foundry agent.

**Legend:** ⚠️ **Check** = a course claim that conflicts with the Learn modules or labs, or looks wrong · ➕ **Added** = my addition, not from the course files.

---

## 0. What this file adds to the Learn modules

| Topic | Already in Learn | What this file adds |
| --- | --- | --- |
| Keys vs Entra ID, `DefaultAzureCredential` basics, `az login` | Module 3 §1.2, §3.3 | Credential order, three runtime scenarios, client credentials flow |
| Managed identity | Module 3, one line | What it is; system- vs user-assigned |
| RBAC and the role needed to call agents | Not covered (Module 3 says the role name is unverified) | Least privilege; control plane vs data plane; the role Lab 2 names |
| Service principals, client ID, secret, certificate | Not covered | Full |
| Entra Agent ID: blueprints, Conditional Access, access packages, sponsor | Not covered | Full |
| Agents in code: versioning, conversations, `agent_reference` | Not covered (Module 3 covers `previous_response_id` only) | Lab 2 |

---

## 1. Why an agent needs its own identity

Without its own identity, an agent **acts as the developer or user who runs it**. This causes two problems:

- **Auditing:** you can't tell what the agent did apart from what the human did.
- **Access:** you can't restrict the agent separately; it gets everything the human has.

**Entra Agent ID** gives each agent its **own identity**, so it can be audited and restricted on its own, with a human **sponsor** accountable for it.

---

## 2. Service principals

- A **service principal** is the Azure term for a **non-human identity** (an app or agent). Think of it as a digital driver's license for software.
- **How it signs in:**
  - A human uses a username and password.
  - A service principal uses a **client ID plus a secret or certificate**.
- **Registering an agent** with Entra Agent ID creates a service principal for it in your Entra tenant.
- **One agent, one identity:** two agents can't share one. That is what makes per-agent auditing and permissions possible.

⚠️ **Check:** the course's click-path is "In project settings select *Enable Entra Agent ID*; then generate a secret or upload a certificate". The Learn modules and labs don't confirm this flow, and Entra Agent ID was in preview in 2026. Learn the *concepts* (own identity, sponsor, least privilege), and verify the setup steps against current Microsoft Learn before relying on them.

---

## 3. Credentials: from weakest to strongest

| Credential | Secret? | Notes |
| --- | --- | --- |
| **Client ID** | No, public | Identifies *which* app or agent. Can appear in logs |
| **Client secret** | Yes | A password-like string. **Expires.** Can be accidentally copied as plain text |
| **Certificate** | Private key | More secure than a secret; cryptographic, harder to leak by copy-paste |
| **Managed identity** | None that you handle | Azure creates and rotates the credential; your code never sees it |

Course priority order (Unit 3 summary): **managed identity (best) → environment variables with a secret → hardcoded (never)**.

---

## 4. The client credentials flow

This is how a non-human identity gets a token:

```
agent ── client ID + secret/cert ──► Microsoft Entra ID
agent ◄──────── access token (valid ~1 hour) ──┘
agent ── Authorization: Bearer <token> ──► Azure API
```

- **The token:** a time-limited pass, typically about **1 hour**, so a leaked token expires quickly.
- **Keys vs tokens:** an API key goes in an `api-key` header and never expires until rotated. A token goes in `Authorization: Bearer`.

---

## 5. `DefaultAzureCredential`: one line of code, every environment

Module 3 covers the basics. The course adds the order and the scenarios.

**Order it tries:** environment variables → **managed identity** → Visual Studio / VS Code login → **Azure CLI login**. Lab 2 gives the same order.

- ⚠️ **Check:** the Unit 3 summary slide shows a *different* order ("Local → Managed Identity → Env Vars"), which contradicts the course's own earlier slide and Lab 2. Go with environment variables first.
- ➕ **Added:** the real chain has more steps (for example workload identity and Azure PowerShell), and the exact list changes between SDK versions. For the exam, know that environment variables come before managed identity, and both come before the developer logins.

**Three scenarios, no code change:**

| Where the code runs | What `DefaultAzureCredential` uses |
| --- | --- |
| Your laptop | Your `az login` (or VS Code) session |
| Azure, with managed identity enabled (e.g. Agent Service) | The managed identity |
| Somewhere without managed identity | `AZURE_CLIENT_ID`, `AZURE_CLIENT_SECRET`, `AZURE_TENANT_ID` environment variables (a service principal with a secret) |

---

## 6. Managed identity

- **Enable it:** turn it on for an Azure resource, and Azure creates a service principal and **manages and rotates its credentials**. Your code never holds a secret; Azure injects the credentials at runtime.
- **In the labs:** every Bicep template sets `identity: { type: 'SystemAssigned' }` on the Foundry resource and the project.
- ➕ **Added:** there are two kinds.
  - **System-assigned:** tied to one resource and deleted with it. This is what the labs use.
  - **User-assigned:** a standalone identity that you can attach to several resources and that outlives them.

---

## 7. Permissions: RBAC and least privilege

- **RBAC:** permissions are granted by assigning a **role** to an identity at a **scope**: *who + role + scope*. Agents are assigned roles exactly like users. Portal path: resource → **Access control (IAM)** → Add role assignment → pick the agent's service principal.
- **Least privilege:** give only what's needed. An agent that reads customer names should not be able to delete. Example: *Storage Blob Data Reader* on one container.

### Control plane vs data plane

From Lab 2, and a common cause of 401 and 403 errors:

| | Control (management) plane | Data plane |
| --- | --- | --- |
| Does | Create and configure resources | *Use* them: inference, agents, conversations |
| Example roles | Owner, Contributor | A data role such as **Azure AI User** (named in Lab 2) |
| Trap | Owner or Contributor on the resource group is **not enough** by itself to call agents or models | Assign a data-plane role to the identity that calls the API |

⚠️ **Check:** Learn Module 3 marks the exact role name as unverified, and Lab 2 names *Azure AI User*. Confirm the role for your scenario on Microsoft Learn.

None of the lab Bicep templates create a role assignment. That's why the role often has to be added by hand.

---

## 8. Entra Agent ID governance

Units 2 and 3 cover these together.

| Concept | What it is | Key details from the course |
| --- | --- | --- |
| **Agent Identity Blueprint** | A reusable **permission template**: a list of role assignments (e.g. Storage Blob Data Reader on container A, Cosmos DB Reader on database B) | Apply it to many agents of the same type. **Update the blueprint once, and every agent using it gets the change** |
| **Conditional Access** | Conditions that must be true **before the agent can act** | Network location (only from the corporate IP range), time window (refunds only 9–5), **risk level** (unusual activity → block until the sponsor approves) |
| **Access Package** | A **bundle** of permissions, often **time-limited** | Request (developer or sponsor) → approve (manager) → granted, e.g. for 24 hours → **expires automatically**. Prevents permission creep |
| **Sponsor** | The **named human accountable** for the agent | **Mandatory**, can't be empty. Can have a primary and a backup. Reviews logs, approves access-package requests, gets security alerts |
| **Sponsor lifecycle** | What happens when the sponsor leaves | Agents are **suspended** until a new sponsor is assigned (prevents orphaned agents). Suspended agents reject all requests; reassignment resumes them |

**Blueprint vs Agent ID:** the Agent ID is *the identity*; the blueprint is *the permission template applied to it*.

⚠️ **Check:** the course's very specific numbers and messages ("suspended within 24 hours", the error text "Agent suspended – no sponsor assigned", "weekly log reviews") don't appear in the Learn modules. Treat them as illustrative. The tested ideas are mandatory sponsor, suspension when orphaned, and time-bound access.

### Which tool for which requirement?

| Requirement | Use |
| --- | --- |
| "Same permissions for 50 support agents, updated centrally" | Blueprint |
| "Only during business hours / from the corporate network" | Conditional Access |
| "Sensitive data access for 24 hours, with approval" | Access Package |
| "A human must be accountable for the agent" | Sponsor |
| "Grant read access to one storage container" | RBAC role assignment |

---

## 9. Auditing agent actions

- **Each audit entry** includes the agent's client ID, the action (e.g. "deleted record 12345"), the timestamp, and the source IP.
- **Two entries per invocation:** *user → called agent* and *agent → called database*. This separates **user intent** from **agent action**.
- **To investigate an incident,** filter Azure Monitor logs by the agent's client ID.

---

## 10. Lab 2: register an agent and chat with it

### Flow

```
resource_deployment.bicep → Foundry resource + project + deployment
   outputs: project_endpoint, llm_model_deployment_name
agent_deployment.py + config.yaml → creates agent "basicAgent" v1 = {deployment, instructions}
agent_execution.py → conversation → add user message → responses.create(agent_reference) → print
```

The Bicep is the same pattern as Lab 1 (see the Bicep file). What's new is the **project endpoint** output:
`https://<resource>.services.ai.azure.com/api/projects/<project>`

### Registering the agent (`agent_deployment.py`)

Illustrative code:

```python
from azure.identity import DefaultAzureCredential
from azure.ai.projects import AIProjectClient
from azure.ai.projects.models import PromptAgentDefinition

with AIProjectClient(endpoint=os.getenv("PROJECT_ENDPOINT"),
                     credential=DefaultAzureCredential()) as project_client:
    agent = project_client.agents.create_version(
        agent_name=config["agent_name"],                    # "basicAgent"
        definition=PromptAgentDefinition(
            model=os.getenv("LLM_MODEL_DEPLOYMENT_NAME"),   # deployment name
            instructions=config["system_prompt"]))
```

- **An agent** is a saved server-side configuration: **deployment + instructions** under a name. Any client can use it by name without resending the prompt.
- **Versioning:** `create_version` creates **v1** the first time and **v2, v3…** on later runs. Old versions stay, so you can pin and roll back.
- **`PromptAgentDefinition`** is a prompt-based agent (model + instructions). Other kinds exist, such as workflow and hosted agents.
- **Error handling:** `HttpResponseError` is caught to show Azure's error message, then re-raised. `main()` returns 0 or 1 as the process exit code, which is how CI detects failure.
- **`yaml.safe_load`:** builds only plain data, never arbitrary Python objects.

### Chatting with the agent (`agent_execution.py`)

Illustrative code:

```python
project_client = AIProjectClient(endpoint=endpoint, credential=DefaultAzureCredential())
openai_client = project_client.get_openai_client()   # OpenAI SDK, pre-pointed + pre-authenticated

conversation = openai_client.conversations.create()  # ONCE, before the loop
while True:
    openai_client.conversations.items.create(
        conversation_id=conversation.id,
        items=[{"type": "message", "role": "user", "content": input("You: ")}])
    response = openai_client.responses.create(
        conversation=conversation.id,
        extra_body={"agent_reference": {"name": agent_name, "version": agent_version,
                                        "type": "agent_reference"}})
    print(response.output_text)
```

- **`get_openai_client()`:** Foundry exposes an **OpenAI-compatible API**. You get a normal `openai` client that is already pointed at the project and authenticated.
- **Conversation:** a **server-side** object that stores history as **items** (messages, tool calls, tool outputs). Create it **once**; creating it inside the loop would make the agent forget every turn.
- **`responses.create`:** the **Responses API**. The `conversation=` argument tells it to read the stored history.
- **`extra_body`:** the OpenAI SDK's way to send fields it doesn't know about. `agent_reference` is Foundry-specific, so no `model=` and no system prompt are sent; the agent version supplies both.
- **Error handling in the loop:** errors are caught inside the loop, so one failed request doesn't end the chat.

### Three ways to keep conversation state

| Approach | Where you saw it | Who stores history | What you send each turn |
| --- | --- | --- | --- |
| Client-side list + Chat Completions | Lab 1 | Your code | The **whole** message list |
| `previous_response_id` + Responses | Learn Module 3 §5.3 | The service | Only the new input + the previous response ID |
| **Conversation object** + Responses + `agent_reference` | Labs 2–4 | The service (project) | Only the new message item |

In all three, the model still **processes the history as input tokens** (Module 3 §5.4).

### Lab 2 gotchas

- `AGENT_VERSION` is hardcoded to `"1"` in `launch.json`. After you redeploy with a new prompt (v2), the chat **keeps using v1** until you change it.
- **Missing data-plane role:** this is the first thing to check on a 401 or 403 (§7).
- **Relative path:** `config.yaml` is loaded by relative path, so run the script from the repo root.

---

## 11. Exam traps

| Trap | Correct idea |
| --- | --- |
| "The client ID is a secret" | It's public; the secret or certificate is private |
| "Secrets are as good as managed identity" | Managed identity: no secret to store, leak or rotate |
| Owner on the resource group = can call the agent | You need a **data-plane** role |
| "`DefaultAzureCredential` needs different code in prod" | Same code; it picks the credential per environment |
| Blueprint vs Access Package | Blueprint = standing template for many agents; Access Package = time-bound bundle on request |
| Conditional Access = RBAC | RBAC = *what* the agent may access; Conditional Access = *under which conditions* |
| "Agents can run without a sponsor" | A sponsor is mandatory; agents are suspended if orphaned |
| Redeploying an agent updates the running chat | It creates a new **version**; clients pinned to the old version don't change |

## 12. Key takeaways

1. Each agent gets its own service principal, so it can be audited and restricted on its own.
2. Credential strength: managed identity > certificate > secret > hardcoded (never).
3. Client credentials flow → a bearer token valid for about 1 hour.
4. `DefaultAzureCredential` gives one code path for local, Azure and service-principal setups.
5. Least privilege through RBAC; data-plane roles are needed to call models and agents.
6. Governance: blueprints (templates), Conditional Access (conditions), Access Packages (time-bound), sponsor (accountability).
7. Lab 2 pattern: `AIProjectClient` → `agents.create_version(PromptAgentDefinition)` → `get_openai_client()` → conversation → `responses.create(agent_reference)`.

## 13. Practice questions

**Q1.** Code runs on a laptop in dev and on an Azure resource with managed identity in prod. You want no code changes and no stored secrets in prod. What do you use?
A. `AzureKeyCredential` with the key in an environment variable · B. `DefaultAzureCredential` · C. A certificate checked into the repo · D. Client secret in `config.yaml`

**Q2.** An agent must access the HR database only while processing one approved request, and lose access automatically after a day. What fits best?
A. An Agent Identity Blueprint · B. A Conditional Access time-window policy · C. An Access Package with expiration · D. The Owner role

**Q3.** A developer is Contributor on the resource group, but `responses.create` against the agent returns 403. What's the most likely fix?
A. Rotate the API key · B. Assign a data-plane role (such as Azure AI User) on the Foundry resource · C. Recreate the conversation · D. Increase capacity

**Q4.** You ran `agent_deployment.py` again with a new system prompt, but chat replies still follow the old prompt. Why?
A. Prompts are cached for 24 hours · B. The client still references agent version 1 · C. Conversations store the system prompt · D. `create_version` overwrote nothing because the name was the same

**Answers.**
- **Q1: B.** It uses the CLI login locally and the managed identity in Azure. A, C and D store secrets.
- **Q2: C.** Time-bound and approval-based is the definition of an Access Package. A is a standing template; B restricts the time of day, not the duration.
- **Q3: B.** Control-plane roles don't grant data access. A doesn't apply to token auth; D would cause 429, not 403.
- **Q4: B.** The new prompt became v2; `AGENT_VERSION` is still 1. D is the tempting distractor, but a new version *was* created.
