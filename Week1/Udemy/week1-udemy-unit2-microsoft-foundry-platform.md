# Udemy Unit 2: Microsoft Foundry, the Agent Development Platform (+ Lab 1)

**Exam:** AI-103 · **Plan position:** Week 1, Course · **Sources:** Udemy Unit 2 slides (16) and the Lab 1 code summary (Model Deployments).
**Goal of this file:** how Foundry is organized, how agents and models are reached, and what Lab 1 shows in code, minus what the Learn modules already explain.

**Legend:** ⚠️ **Check** = a course claim that conflicts with the Learn modules or labs, or looks wrong · ➕ **Added** = my addition, not from the course files.

---

## 0. What this file adds to the Learn modules

| Topic | Already in Learn | What this file adds |
| --- | --- | --- |
| Foundry resource → projects hierarchy | Module 1 §3.2 | ⚠️ The course's "Hub" version, and what lives at each level in the labs |
| Endpoint types | Module 1 §3.3, Module 3 §3.1 | Corrections to the course's examples; key handling |
| Keys vs Entra ID, `DefaultAzureCredential` | Module 1 §1.3, Module 3 §1.2 | Key rotation and storage patterns |
| Agent Service | Module 1 §1.4, a name only | Runtime, scaling, develop vs deploy |
| Model catalog, deployment types | Module 2 §2, §4 | ⚠️ One wrong course claim about "reserving a copy" |
| Bicep, soft delete, purge, Chat Completions in code | Module 3 covers the Chat Completions API | Lab 1 in code (Bicep detail is in the Bicep file) |

---

## 1. Why Foundry exists (Azure AI Studio → Foundry)

- **Azure AI Studio** was Microsoft's previous platform. It treated AI as **single model calls** and lacked native agent memory, multi-agent orchestration, and per-agent identity.
- **Foundry** bundles what an agent needs into one service:
  - the **model catalog**
  - **Agent Service** (the runtime)
  - **Foundry Trace** (debugging)
  - **Entra Agent ID** (identity)
  - safety tools
- **Without Foundry** you would stitch together Azure OpenAI, App Service, Cosmos DB and Azure Monitor yourself.

---

## 2. The hierarchy: the course vs the Learn modules and labs

⚠️ **Check: this is a conflict.**

| | Course slides | Learn Module 1 §3.2 and all four labs |
| --- | --- | --- |
| Chain | Subscription → **Hub** → Project → Agent Service deployment | Subscription → Resource group → **Foundry resource** → Projects |
| Top Foundry container | Hub | Foundry resource (`Microsoft.CognitiveServices/accounts`, `kind: AIServices`) |
| Where model deployments live | "Shared models" in the Hub | **Child of the Foundry resource**, shared by all its projects |

➕ **Added:** "Hub" belongs to the **older hub-based project** type. The current Foundry project, the one the labs deploy, has no hub.

- **For the exam:** use the Learn and lab version.
- **If a question says "hub":** recognize it as the older model.
- **The course ideas still hold:**
  - one top-level container per team or business unit isolates access, cost and region
  - one project per agent solution

### What lives where (from the lab Bicep and code)

| Level | Holds |
| --- | --- |
| **Foundry resource** | Model deployments, API keys, endpoint subdomain, RAI (guardrail) policies, a managed identity |
| **Project** | Agents (versioned), conversations, files, evaluations, its own managed identity |
| **Agent** | Model deployment + instructions (+ tools and guardrails) |

Example: one project holds a customer support agent, and another project under the same resource holds an inventory agent.

---

## 3. Foundry Agent Service: the runtime

- A **fully managed hosting platform**: it runs your agents, scales them automatically under load, and monitors health. You don't manage servers.
- **Develop vs deploy:** you build and test in a project; the deployed version serves live users.
- ⚠️ **Check:** the course says "you upload your agent code". In Labs 2–4, a **prompt agent** is a *definition* (model + instructions + optional guardrails) registered through the SDK. No code is uploaded. Lab 2 notes that other agent kinds exist (workflow and hosted agents); uploaded code applies to those, not to prompt agents.

---

## 4. Model catalog and deployments: only the additions

Module 2 §2 and §4 cover the catalog and deployment types. The course adds:

- The catalog lists models from Microsoft (Phi), OpenAI (GPT) and other providers in one place.
- An agent uses a **deployed** model as its reasoning engine. Different agents can use different models.
- ⚠️ **Check:** "Deploying means reserving a copy of a model exclusively for your agent." This is true only for **Provisioned (PTU)** deployments. Standard and GlobalStandard deployments are **shared, pay-per-token** capacity (Module 2 §4). The labs all use GlobalStandard.

---

## 5. Endpoints and API keys

Endpoint formats are covered in Module 1 §3.3 and Module 3 §3.1.

- ⚠️ **Check:** the course's example URL `https://your-project.foundry.azure.com/agent` is not the real format. The real project endpoint (Lab 2 output) is
  `https://<resource>.services.ai.azure.com/api/projects/<project>`
- ⚠️ **Check:** "Each endpoint has an associated API key." Keys belong to the **Foundry resource**, not the endpoint, and can be **turned off entirely** with `disableLocalAuth: true` (Bicep file). Then only Entra ID works.

### API key rules from the course (exam-relevant)

- A key is a password for your code, sent with every request; wrong key means rejected.
- **Storage:** environment variables or **Azure Key Vault**. Never in source code.
- **Rotation:** rotate regularly. Foundry lets you generate new keys and disable old ones without redeploying. Content Safety resources come with **two keys** (primary and secondary).
  - ➕ **Added:** two keys let you rotate with no downtime: switch apps to key 2, regenerate key 1, and repeat next time.

### Coding pattern: getting endpoints and credentials (best to worst)

| Pattern | How | When |
| --- | --- | --- |
| `DefaultAzureCredential()` | No key at all; uses the CLI login locally and a managed identity in Azure | Default choice (the labs do this) |
| Key Vault | The code authenticates to Key Vault, then reads the secret | Production, when a key is unavoidable |
| Environment variables | `os.getenv("FOUNDRY_ENDPOINT")` | Endpoints and names; keys only in dev |
| Hardcoded in source | — | Never |

---

## 6. Agent governance terms (preview)

Unit 2 introduces four Entra Agent ID governance ideas: **Agent Identity Blueprints**, **Conditional Access**, **Access Packages**, and the **Sponsor lifecycle**. Unit 3 repeats them in more depth, so they're covered together in the [Unit 3 file](week1-udemy-unit3-entra-agent-id.md) §8 to avoid duplication.

---

## 7. Lab 1: deploy a model with Bicep and chat with it

### What it builds

A Bicep template deploys a Foundry resource, a project, and one chat-model deployment. A Python script then runs a command-line chatbot against that deployment.

```
00_environment_setup  →  venv, packages, Azure CLI + Bicep, az login
01_resource_deployment →  az group create + az deployment group create (Bicep)  →  outputs endpoint + deployment name
llm_execution.py       →  interactive chat loop
02_resource_deletion   →  delete resource group → list soft-deleted accounts → purge
```

### Infrastructure (Bicep detail in the [Bicep file](week1-udemy-special-bicep-deployment.md))

| Resource | Key settings |
| --- | --- |
| `Microsoft.CognitiveServices/accounts` | `kind: AIServices`, SKU `S0`, `SystemAssigned` identity, `disableLocalAuth: false` (keys still allowed) |
| `.../projects` | Child of the account |
| `.../deployments` | SKU `GlobalStandard`, capacity 30, format `OpenAI` |

**Outputs:** `openai_endpoint` and `llm_model_deployment_name`. These are copied into the environment variables `OPENAI_ENDPOINT` and `MODEL_DEPLOYMENT_NAME`.

### The Python pattern: OpenAI SDK + Entra ID + Chat Completions

Illustrative code, reconstructed from the summary:

```python
from openai import OpenAI
from azure.identity import DefaultAzureCredential, get_bearer_token_provider

token_provider = get_bearer_token_provider(
    DefaultAzureCredential(), "https://cognitiveservices.azure.com/.default")

client = OpenAI(base_url=os.getenv("OPENAI_ENDPOINT"), api_key=token_provider)

conversation_history = [{"role": "system", "content": config["system_prompt"]}]
while True:
    conversation_history.append({"role": "user", "content": input("You: ")})
    resp = client.chat.completions.create(
        model=os.getenv("MODEL_DEPLOYMENT_NAME"),   # deployment name, not model name
        messages=conversation_history)               # the FULL history every turn
    reply = resp.choices[0].message.content
    conversation_history.append({"role": "assistant", "content": reply})
```

What to notice:

- **Keyless auth:** the token provider is passed as `api_key`. No secret appears in code. This is Module 3 §3.3's "Entra token provider" method.
- ➕ **Added, scope:** the lab uses the scope `https://cognitiveservices.azure.com/.default`, while Learn Module 3 uses `https://ai.azure.com/.default`. Recognize both. If you get a 401, check the scope.
- **Chat Completions is stateless.** The whole `conversation_history` list is resent every turn, so the token cost grows each turn.
- **`model=` takes the deployment name** (Module 2 and 3 trap).
- **The system prompt comes from `config.yaml`** (replies of at most 100 words), so behavior changes without editing code.

### What Lab 1 shows that the Learn modules don't

- The full IaC lifecycle: create → deploy → delete → **purge**.
- **Soft delete:** a deleted Foundry or Cognitive Services account stays recoverable and **keeps its name reserved** until purged.

### Lab 1 issues to remember

1. **No role assignment in the Bicep.** Token-based calls need a data-plane role on the resource (see the Unit 3 file §7). Expect a 401 or 403 without it.
2. **Capacity:** the code comment says "requests per minute". It's actually quota units of about 1,000 tokens per minute (TPM). See the Unit 5 file §8.
3. **Stale comment:** a comment names a different model than the one the code deploys.
4. **Unpinned packages:** `requirements.txt` doesn't pin versions.
5. **The `.sh` scripts:** they use PowerShell backtick line continuations, so they run in PowerShell, not bash.
6. **Purge script:** it hardcodes names and a region. Check them before running the purge.

---

## 8. Exam traps

| Trap | Correct idea |
| --- | --- |
| "Hub is the top Foundry container" | Current model: Foundry resource → projects (hub = older hub-based projects) |
| "Deployments belong to a project" | They're children of the **resource**, shared by its projects |
| "Deploying reserves a dedicated copy" | Only Provisioned does; Standard and GlobalStandard are shared pay-per-token |
| "Keys belong to the endpoint and are always on" | Keys belong to the resource; `disableLocalAuth: true` turns them off |
| "Environment variables make a key safe" | Still a secret (Module 3). Prefer Entra ID, or Key Vault if a key is required |
| "Deleting the resource group frees the name" | Soft-deleted accounts hold the name until **purged** |

## 9. Key takeaways

1. Foundry = catalog + Agent Service + Trace + Agent ID + safety, in one place.
2. Resource → projects. Deployments, keys and guardrail policies sit on the resource; agents and conversations sit in the project.
3. Agent Service is a managed runtime; prompt agents are definitions, not uploaded code.
4. Prefer `DefaultAzureCredential` (no key) → Key Vault → environment variables → never hardcode.
5. Lab 1 pattern: OpenAI SDK + Entra token provider + Chat Completions, with client-side history resent every turn.
6. Clean up with delete **and purge**.

## 10. Practice questions

**Q1.** Two projects in the same Foundry resource need the same `gpt` deployment. What should you do?
A. Deploy the model in each project · B. Use the single deployment on the resource from both projects · C. Create a hub · D. Copy the API key into both projects

**Q2.** Security requires that no application can call your Foundry resource with an API key. What do you configure?
A. Rotate keys daily · B. Store keys in Key Vault · C. Set `disableLocalAuth: true` and use Entra ID · D. Remove the endpoint

**Q3.** You delete a resource group containing a Foundry resource, then redeploy with the same resource name and get a "name already in use" error. Why?
A. Resource groups can't be reused · B. The account is soft-deleted and must be purged · C. The region is full · D. Bicep caches names

**Answers.**
- **Q1: B.** Deployments are children of the resource and shared by its projects. A wastes quota; C is the old model; D is unrelated.
- **Q2: C.** Only disabling local auth blocks keys. A and B still allow keys.
- **Q3: B.** Soft delete keeps the name reserved until purge.
