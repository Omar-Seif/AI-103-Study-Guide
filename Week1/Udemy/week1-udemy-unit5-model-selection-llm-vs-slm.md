# Udemy Unit 5: Model Selection, LLMs vs SLMs for Agent Tasks (+ Lab 4)

**Exam:** AI-103 · **Plan position:** Week 1, Course · **Sources:** Udemy Unit 5 slides (16) and the Lab 4 code summary (SLM vs LLM agents).
**Goal of this file:** choosing the right model per task, capacity and quota, latency and cost trade-offs, routing, and how Lab 4 swaps models without code changes.

**Legend:** ⚠️ **Check** = a course claim that conflicts with the Learn modules or labs, or looks wrong · ➕ **Added** = my addition, not from the course files.

---

## 0. What this file adds to the Learn modules

| Topic | Already in Learn | What this file adds |
| --- | --- | --- |
| LLM vs SLM basics, Phi-4 as an SLM | Module 2 §2.3 | Phi family sizes, task matching, ⚠️ size-threshold issues |
| Benchmarks, cost per 1M tokens, latency metrics | Module 2 §1, §3 | Volume math, reasoning tokens, multi-step latency |
| Deployment types (Global Standard, Provisioned…) | Module 2 §4 | — |
| **Capacity, TPM, quotas, 429** | Not covered | Full |
| **Routing and escalation (multi-model agents)** | Not covered | Full |
| System instructions by model size | Not covered | Full |
| `azure-ai-inference` SDK, path-style REST URL | Not covered (Module 3 uses the OpenAI SDK) | Recognize it in code questions |
| Streaming | Module 3 §5.5 (code) | When to stream, ⚠️ "batched" naming trap |

---

## 1. LLM vs SLM

| | LLM | SLM |
| --- | --- | --- |
| Course size definition | **> 10B parameters** | **< 10B**, typically 1–7B |
| Strengths | Complex multi-step reasoning, nuanced instructions, context, creativity | **Narrow, well-defined, high-volume** tasks: classification, summarization, entity extraction, simple Q&A, routing |
| Cost per token | Higher | Much lower |
| Latency | Higher | Much lower |
| Where it runs | Data-center GPUs | Often a single GPU, laptop or edge device (open-weight models like Phi) |

⚠️ **Check, size thresholds:**
- The course says SLMs are under 10B, but then calls **Phi-3 medium (14B)** and **Phi-4 (14B)** SLMs, which contradicts that.
- Lab 4: there is **no official threshold**; "small" is relative and shifts over time.
- **For the exam:** reason from **capability, cost and latency**, not a parameter count.

⚠️ **Check:** "GPT-5 has over 1 trillion parameters". OpenAI doesn't publish parameter counts (Lab 4). Ignore the number.

### Microsoft's Phi family (SLMs)

| Model | Size |
| --- | --- |
| Phi-3 mini | 3.8B |
| Phi-3 small | 7B |
| Phi-3 medium | 14B |
| Phi-4 | 14B, improved reasoning |

Phi models are trained on **high-quality synthetic data and filtered web content**, not raw internet dumps. That is why they're efficient for their size.

### "SLM" in Lab 4 isn't a textbook SLM

Lab 4 pairs **gpt-5 (LLM)** with **gpt-5-nano ("SLM")**:

- gpt-5-nano is "small" only as **the cheapest, fastest tier of the family**; its size isn't published.
- It's **cloud-API only**, so it can't run on your own device.
- **So the lab demonstrates the cost, speed and quality trade-off, not edge deployment.** A textbook SLM is an open-weight model like **Phi**.

### The course's frontier-model slide

⚠️ **Check:** the slide calls it "GPT-5.6, text + image + audio, 1,000,000-token context". The slide mixes GPT-5, GPT-5.5 and GPT-5.6, and neither the labs nor the Learn modules confirm these specs. Module 2 says to **learn categories, not model names**, because they change. The idea to keep: **use the frontier LLM as the manager agent, for complex planning, or when accuracy matters most.**

---

## 2. Matching the model to the task

| Agent task | Pick | Why |
| --- | --- | --- |
| Plan a trip with flights, hotels and activities | LLM | Multi-step reasoning |
| Summarize 10,000 reviews per hour | SLM (e.g. Phi-3 mini) | Volume + cost + speed |
| Classify support tickets into 20 types | SLM (e.g. Phi-3 small) | Narrow, repetitive |
| Manager or orchestrator in a multi-agent system | LLM | Plans and coordinates |
| Fast sub-agents (extract, classify, route) | SLM | Latency adds up across steps |

**How to choose** (Lab 4):
1. Start with the **smallest** model that might work.
2. Test it on realistic tasks.
3. Move up only where quality isn't good enough.

➕ This matches Module 2's "don't always choose the biggest model" trap.

---

## 3. Cost

- **Course figures:** SLMs cost **10–50× less per token**. The example is $0.01 per 1K input tokens for the LLM vs $0.0002 for Phi-3 mini, so 1M tokens a day costs $10 vs $0.20.
  - ⚠️ **Check:** these prices are illustrative and unverified.
- **Lab 4 figures:** gpt-5-nano lists at **$0.05 / $0.40 per 1M** input / output tokens; gpt-5 at about **$1.25 / $10**, so roughly **25×**. That's OpenAI list price; Azure's may differ.
- **For the exam:** know the **ratio idea** and how to compare (Module 2: compare per 1M tokens at a 3:1 input:output ratio), not the dollar figures.

### Hidden cost drivers

- **Reasoning tokens:** reasoning models (gpt-5 and gpt-5-nano are both reasoning models) spend hidden "thinking" tokens **billed as output**. A short answer can cost more than its length suggests.
- **A growing context:** the conversation history is reprocessed as input every turn, so long chats cost more, especially on the expensive model.

---

## 4. Latency

- **Course figures:** LLM about **500–2000 ms**, SLM about **50–200 ms**. These are illustrative, not guarantees.
- **The agent problem:** one 2-second reply feels fine, but **10 steps × 2 s = 20 s** feels broken.
- **Ways to reduce latency:**
  - Use SLMs for fast sub-agents.
  - Keep the LLM for the manager only.
  - **Cache** repeated responses (Week 6, Redis).
  - Stream to the user (§9).

➕ Module 2 §1 measures this as **TTFT** (time to first token) and P50/P95/P99 latency.

---

## 5. Multi-model agents: routing and escalation

```
user input ─► SLM (intent classification)
                ├─ simple ("check balance") ─► SLM answers directly
                └─ complex ("plan a dispute strategy") ─► escalate to LLM
```

- **Routing:** a cheap SLM classifies intent first.
- **Escalation:** only complex requests go to the LLM.
- **The payoff:** if about 90% of requests stay on the SLM and about 10% escalate, the total cost drops sharply while hard cases keep LLM quality.
- **Lab 4 doesn't implement routing.** You pick the model manually at deploy time.

---

## 6. Writing system instructions per model size

| | LLM | SLM |
| --- | --- | --- |
| Handles | Long instructions with conditional logic: "If the user asks for a refund, check the order date; under 30 days, approve" | **Short, direct** instructions: "Classify tickets into Billing, Technical, Account" |
| Risk | — | Follows complex or multiple rules **less reliably** |

**Always test the prompt on the chosen model.** One that works on the LLM may fail on the SLM.

Lab 4 example: the prompt says "max output is 100 words". That's a **request, not an enforced limit**, and smaller models may ignore it more often. For a hard cap, use `max_output_tokens` (Module 3).

---

## 7. Deployment lifecycle: only the additions

Module 2 §4 covers deployment types and steps. The course adds:

- **Deploy settings:** model, **deployment name**, **capacity (TPM)**, region.
- **Lifecycle actions:**
  - **update:** move to a new model version
  - **scale:** change capacity
  - **delete:** stop paying
- ⚠️ **Check:** "deploying reserves a dedicated copy" again. That's only true for Provisioned (see the Unit 2 file §4).

---

## 8. Capacity, TPM, quotas and 429

**This is not in the Learn modules, and it's exam-relevant** ("manage quotas, scaling, rate limits").

| Term | Meaning |
| --- | --- |
| **TPM** | Tokens per minute (sent + received) a deployment can process. The course says 10,000 TPM handles moderate traffic |
| **Capacity** (Bicep `sku.capacity`) | A number of **quota units**. For these OpenAI deployments, 1 unit ≈ **1,000 TPM**, and **RPM** (requests per minute) is derived from it. The ratio varies by model |
| **Quota** | Each **region** has a quota per model per subscription. Deployments draw from it; **request an increase** for high volume |
| **429** | "Too many requests": you exceeded the rate limit. Requests fail until the window resets |

**Lab 4 example:** the LLM got capacity **1** (about 1K TPM) and the SLM capacity **50** (about 50K TPM). The LLM gets throttled almost immediately, which makes the comparison **unfair**. Give both enough capacity.

⚠️ **Check:** the code comments in Labs 1, 2 and 4 say capacity is "requests per minute". That's wrong (see above).

**Monitoring:** Foundry shows TPM usage in its metrics.

---

## 9. Calling a deployed model: the course's pattern vs the Learn pattern

**The course pattern** uses the Azure AI Inference SDK and a key. Illustrative code:

```python
from azure.ai.inference import ChatCompletionsClient
from azure.core.credentials import AzureKeyCredential
client = ChatCompletionsClient(endpoint=ENDPOINT, credential=AzureKeyCredential(KEY))
response = client.complete(messages=[...])
print(response.choices[0].message.content)
```

**The course's REST pattern** puts the deployment name **in the path**, sends an `api-version`, and authenticates with an `api-key` header:

`POST https://<endpoint>/openai/deployments/<deployment>/chat/completions?api-version=...`

⚠️ **Check:** the slide's example URL (`yourproject.foundry.azure.com/models/...`) isn't a real format.

➕ **Added, compare with the Learn and lab pattern:**

| | Course slide | Learn Module 3 and Labs 1–4 |
| --- | --- | --- |
| SDK | `azure-ai-inference` (`ChatCompletionsClient.complete`) | `openai` SDK (+ `azure-ai-projects` for agents) |
| Endpoint | Path-style with the deployment in the URL + `api-version` | `/openai/v1` base URL; the deployment goes in the `model` parameter |
| Auth | `api-key` header | **Entra ID** token (`DefaultAzureCredential`) |

**For the exam:** prefer the Learn pattern, but **recognize** `azure-ai-inference` and path-style URLs in code-reading questions. In both, the reply is at `choices[0].message.content` for Chat Completions (`output_text` for Responses).

---

## 10. Streaming vs non-streaming responses

The code is in Module 3 §5.5. The course adds **when to stream**:

| | Streaming (`stream=True`) | Non-streaming (default) |
| --- | --- | --- |
| How | Tokens arrive as they're generated | Wait for the full response |
| Use for | Chat UIs where perceived speed matters | Background jobs, or when you must **parse the complete output** (e.g. JSON) |

⚠️ **Check, naming trap:** the course calls non-streaming responses **"batched"**. That is **not** the **Global Batch deployment type** from Module 2 §4 (async, 50% cheaper, completed within 24 hours). If an exam question says "batch" with a cost and 24-hour context, it means the deployment type.

---

## 11. Lab 4: one agent, two models

### What it builds

```
Foundry resource (kind AIServices)
├── Project                       ← agents, conversations
├── Deployment <prefix>-llm-deploy → gpt-5       (GlobalStandard, capacity 1)
└── Deployment <prefix>-slm-deploy → gpt-5-nano  (GlobalStandard, capacity 50)
```

**The point:** **the agent code doesn't change when you swap models; only a deployment name changes.**

### What's new in the Bicep

- **Two deployments on one resource.** The SLM deployment has `dependsOn: [ llmModelDeployment ]`. Bicep normally deploys independent resources **in parallel**, and two deployments on one account at once can fail with a conflict. `dependsOn` forces them to run one after the other. It's only about ordering; the SLM doesn't use the LLM.
- **Pinned versions:** `version: '2025-08-07'` for both models, so behavior doesn't change unexpectedly.
- **Retirement:** Microsoft lists gpt-5 and gpt-5-nano `2025-08-07` as retiring on **2027-02-06**. After that, the template needs newer models. Model versions retire, so templates need maintenance.
- **Outputs:** `project_endpoint`, `llm_model_deployment_name` and `slm_model_deployment_name`.

### How the swap works

1. Set `LLM_MODEL_DEPLOYMENT_NAME` to **either** the LLM or the SLM deployment name. (The variable name is misleading; it accepts any deployment.)
2. Run `agent_deployment.py`. `agents.create_version(PromptAgentDefinition(model=<that deployment>, ...))` creates a **new version** of the same agent.
3. In `agent_execution.py`, choose the model by setting **`AGENT_VERSION`**. The client code has **no model name**, because the model is baked into the version.

### Running a fair comparison

- Use **identical instructions and identical questions**, so the model is the only variable.
- Compare **quality, speed and token usage**.
- Give both deployments **enough capacity** (see §8).

### Lab 4 gotchas

- **Names are labels:** the agent is called `llmAgent`, but its prompt says "You are a slm agent", and `launch.json` points it at the **SLM** deployment. Names don't decide which model is used.
- **No version printed:** the deploy script prints `agent.id` but not the version, so check the portal.
- **No input checks:** `os.getenv` returns `None` for a missing variable and the script doesn't check it, so you get confusing errors later.
- **Package versions:** they aren't pinned, and the code needs a recent `azure-ai-projects` with `create_version`.

---

## 12. Exam traps

| Trap | Correct idea |
| --- | --- |
| "Always use the biggest model" | Smallest model that meets quality; escalate only when needed |
| Judging by parameter count | Judge by task fit, cost, latency and tested quality |
| 429 = auth problem | 429 = rate limit or quota → raise capacity, request quota, or back off |
| Capacity = requests per minute | Capacity = quota units ≈ 1K TPM each; RPM is derived |
| Comparing models with different prompts or capacity | Same prompts and questions, enough capacity |
| "batched response" = Global Batch | Non-streaming ≠ Batch deployment type |
| Long conditional prompts on an SLM | Keep SLM prompts short and direct; test per model |
| The agent name tells you the model | The **deployment** in the agent version decides it |
| Visible answer length = billed tokens | Reasoning tokens are billed as output too |

## 13. Key takeaways

1. LLM = reasoning and planning; SLM = fast, cheap, narrow, high-volume.
2. Start small, test, escalate. Route simple requests to the SLM and complex ones to the LLM.
3. Latency compounds across agent steps; use SLM sub-agents and an LLM manager, plus caching.
4. Capacity ≈ 1K TPM per unit; regional quotas; 429 means throttled.
5. Write simpler instructions for SLMs; always test per model.
6. Lab 4: swap models by deployment name, which creates a new agent version; the client picks the version.

## 14. Practice questions

**Q1.** An agent classifies 2 million support emails per day into 12 categories. Accuracy on an SLM is within 1% of the LLM. What should you deploy?
A. The LLM for accuracy · B. The SLM · C. Both, alternating · D. The LLM with Provisioned throughput

**Q2.** Users intermittently get HTTP 429 from your deployment during peak hours. What's the most direct fix?
A. Rotate the API key · B. Increase the deployment capacity or request more quota · C. Switch to streaming · D. Assign the Azure AI User role

**Q3.** A support assistant must answer simple account questions instantly and occasionally build complex dispute strategies. Cost matters. What design fits?
A. LLM for everything · B. SLM for everything · C. An SLM classifies intent and answers simple requests, escalating complex ones to an LLM · D. Two separate apps

**Q4.** Your carefully written 40-line conditional system prompt works with the LLM, but the SLM ignores half the rules. What should you do first?
A. Increase temperature · B. Simplify and shorten the instructions, then retest on the SLM · C. Increase capacity · D. Add a content filter

**Q5.** In Lab 4, you redeploy the agent with the SLM deployment name, but chat answers still look like the LLM's. What's the likely cause?
A. The SLM is still provisioning · B. `AGENT_VERSION` still points at the version bound to the LLM · C. Conversations cache the model · D. `dependsOn` blocked the SLM

**Answers.**
- **Q1: B.** At this volume, a near-identical SLM is far cheaper and faster. D adds reserved cost for no gain.
- **Q2: B.** 429 is a rate-limit or quota problem. A and D are auth issues (401/403); C doesn't change throughput limits.
- **Q3: C.** Routing with escalation gives speed and low cost with LLM quality where it's needed.
- **Q4: B.** SLMs need short, direct instructions. A makes it worse; C and D are unrelated.
- **Q5: B.** The model is bound to the agent version; the client must select the new version.
