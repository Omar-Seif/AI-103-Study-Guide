# Udemy Special Unit: Bicep Deployment

**Exam:** AI-103 · **Plan position:** Week 1, Course (Special Unit) · **Sources:** the Bicep Deployment walkthrough summary (templates 01–04, the compiled JSON, the deploy script), plus the Bicep sections of the Lab 1–4 summaries.
**Goal of this file:** read and write a Foundry Bicep template, and run the full deploy → teardown → purge lifecycle. The Learn modules don't cover any of this.

**Legend:** ⚠️ **Check** = unclear or unverified in the sources · ➕ **Added** = my addition, not from the course files.

---

## 0. Exam relevance

- **Not in the Learn modules:** Module 1 §9 says Bicep comes later, and none of the four modules cover IaC.
- **Where it touches the exam:** the objective "Integrate Foundry projects with CI/CD pipelines" (see the Azure setup section of [Plan.md](../../Plan.md)). Expect **concept-level** questions on IaC, idempotency, and keyless or secure configuration (`disableLocalAuth`, managed identity), not Bicep syntax trivia.
- **Its practical value now:** it's how you create and tear down a lab environment repeatably without wasting credit.

---

## 1. IaC concepts

| Concept | Meaning |
| --- | --- |
| **Infrastructure as Code (IaC)** | You **declare** the resources you want in a file instead of clicking in the portal. Repeatable and reviewable |
| **Bicep** | Azure's readable IaC language. It **compiles to an ARM template** (JSON): `az bicep build` produced `01_bicep_script_standard.json` |
| **ARM (Azure Resource Manager)** | Receives the template and creates or updates resources **server-side** to match it |
| **Declarative** | You describe the end state; ARM works out the steps |
| **Idempotent** | Running the same template again changes nothing that already matches. That makes redeploys safe |

---

## 2. Anatomy of a Foundry template

This is a composite of the course templates:

```bicep
// --- Parameters (inputs) ---
param coursePrefix string                                 // no default → REQUIRED at deploy time
param aiFoundryName string = coursePrefix                 // default derived from another param
param aiProjectName string = '${aiFoundryName}-proj'      // ${} = string interpolation
param llmModelDeploymentName string = '${coursePrefix}-llm-deploy'
param location string = resourceGroup().location          // built-in function: RG's region

// --- Foundry resource ---
resource aiFoundry 'Microsoft.CognitiveServices/accounts@2025-06-01' = {
  name: aiFoundryName
  location: location
  identity: { type: 'SystemAssigned' }
  sku: { name: 'S0' }
  kind: 'AIServices'
  properties: {
    allowProjectManagement: true
    customSubDomainName: aiFoundryName
    disableLocalAuth: false
  }
}

// --- Project (child of the resource) ---
resource aiProject 'Microsoft.CognitiveServices/accounts/projects@2025-06-01' = {
  name: aiProjectName
  parent: aiFoundry
  location: location
  identity: { type: 'SystemAssigned' }
  properties: {}
}

// --- Model deployment (child of the RESOURCE, not the project) ---
resource llmModelDeployment 'Microsoft.CognitiveServices/accounts/deployments@2025-06-01' = {
  parent: aiFoundry
  name: llmModelDeploymentName
  sku: { name: 'GlobalStandard', capacity: 1 }
  properties: { model: { name: '<model>', format: 'OpenAI', version: '<version>' } }
}

// --- Outputs (returned after deployment) ---
output project_endpoint string = 'https://${aiFoundry.properties.customSubDomainName}.services.ai.azure.com/api/projects/${aiProject.name}'
output llm_model_deployment_name string = llmModelDeployment.name
```

### Reading the syntax

| Piece | Meaning |
| --- | --- |
| `param` | An input. No default means **required** (`--parameters coursePrefix=...`) |
| `resource aiFoundry '<type>@<apiVersion>'` | `aiFoundry` is a **symbolic name** used only inside the file; the Azure name is `name:`. The API version pins which properties are valid. It's the ARM schema version, **not** the model's API |
| `parent: aiFoundry` | Makes a **child resource**: builds the full resource path and creates an **implicit dependency** (the parent is created first) |
| `dependsOn: [ x ]` | An **explicit** dependency. Used in Lab 4 so two deployments on one account are created **one after the other** instead of in parallel, which avoids a conflict |
| Referencing `aiFoundry.properties...` | Also creates an implicit dependency |
| `output` | Values printed after deployment. They feed the app's environment variables, e.g. `PROJECT_ENDPOINT` and the deployment name |

---

## 3. Foundry resource properties

| Property | Meaning | Why it matters |
| --- | --- | --- |
| `kind: 'AIServices'` | Turns a Cognitive Services account into a multi-service **Foundry** resource | Without it you get a single-service account (e.g. Speech only) |
| `sku: { name: 'S0' }` | Standard paid tier | The usual tier |
| `identity: SystemAssigned` | A managed identity tied to the resource's lifetime | Access to other Azure services with no stored secrets |
| `allowProjectManagement: true` | Lets the resource contain **projects** | No projects without it |
| `customSubDomainName` | Endpoint host `https://<name>.services.ai.azure.com`; must be **globally unique** | Required for Entra ID token auth (Lab 4); the reason for the personal prefix |
| `disableLocalAuth` | `false` = API keys allowed; **`true` = Entra ID only** | `true` is the secure production setting; the labs leave it `false` for convenience |

### Model deployment properties

| Property | Meaning |
| --- | --- |
| `parent: aiFoundry` | Deployments belong to the **resource** and are shared by all its projects |
| `sku.name: 'GlobalStandard'` | Pay-per-token; requests can be routed to any region with capacity (see Module 2 §4 for all types) |
| `sku.capacity` | Quota units ≈ **1K TPM** each, **not** requests per minute (see the Unit 5 file §8) |
| `model.name / format / version` | Which model, which provider format (`OpenAI`), and the **pinned version**, so behavior doesn't change underneath you |

---

## 4. The four course templates

| Template | What it shows |
| --- | --- |
| `01_bicep_script_standard` | The full pattern: resource + project + deployment + outputs |
| `02_bicep_script_debug` | A minimal template: **the resource only** (no project, model or outputs). Useful for isolating a failing deployment |
| `03_bicep_script_latest_model` | Same as 01, with a different model, version and endpoint host |
| `04_bicep_script_improved` | **Everything parameterized** (SKU, capacity, `disableLocalAuth`, model name, format, version), section comments, **resource tags**, and extra outputs |

Template 04 shows good practice: no hardcoded values, tags for cost tracking, and one template reused across environments.

⚠️ **Check:**
- **README mismatch:** the README calls 03 "latest model", but it deploys an *older* model than 01.
- **Endpoint host differs:** 01 outputs `*.cognitiveservices.azure.com/openai/v1`, while 03 and 04 output `*.services.ai.azure.com/openai/v1`.
  - ➕ **Added:** an AIServices resource answers on more than one host. Labs 2–4 use `services.ai.azure.com` for the project endpoint, and Module 3 §3.1 gives the endpoint formats to learn.
- **API versions:** templates 01–03 use `2025-06-01`; 04 and Labs 2–4 use `2026-05-01`.
- **Comment in 04:** it says the API version can't be a parameter (it must be a literal). This isn't verified.
- **Typo:** the output `AI_FOUNDY_NAME` in 04 should be "FOUNDRY".

---

## 5. The deploy → teardown lifecycle

```powershell
az login                                                    # interactive sign-in (deployer)
az group create --name <rg> --location swedencentral
az deployment group create --resource-group <rg> `
    --template-file 01_bicep_script_standard.bicep `
    --parameters coursePrefix=<prefix>                      # ARM deploys the template
az deployment group show --resource-group <rg> `
    --name 01_bicep_script_standard --query properties.outputs   # read the outputs
# ... use the lab ...
az group delete --name <rg>                                 # deletes everything in the group
az cognitiveservices account list-deleted                   # soft-deleted accounts still exist
az cognitiveservices account purge --name <account> `
    --resource-group <rg> --location swedencentral          # permanent delete, frees the name
```

- **The deployment name** defaults to the template file name. That's why `deployment group show --name 01_bicep_script_standard` works.
- **Soft delete:** a deleted Cognitive Services or Foundry account is **retained for a while** (recoverable) and **keeps its name reserved**. **Purge** removes it permanently, so the name can be reused.
  - ➕ Without a purge, redeploying with the same `customSubDomainName` fails with a name conflict.
- **Line continuations:** the script uses PowerShell **backticks**, so run it in PowerShell, not bash.

---

## 6. Gaps in the course templates

| Gap | Why it matters | ➕ Fix |
| --- | --- | --- |
| **No role assignment** | Your identity needs a **data-plane** role to call models and agents with Entra ID (see the Unit 3 file §7). Owner or Contributor isn't enough | Add a `Microsoft.Authorization/roleAssignments` resource granting the role (e.g. Azure AI User) to your principal at the resource scope |
| `disableLocalAuth: false` | Keys stay usable | Set `true` once all code uses `DefaultAzureCredential` |
| Stale comments (the wrong model named; capacity called "requests per minute") | Misleading | Trust the code; capacity ≈ 1K TPM units |
| Purge step hardcodes names and region | It can purge the wrong thing or fail | Parameterize, or check before running |
| Low capacity (1) | Fast 429s | Raise it for anything beyond a smoke test |

---

## 7. Exam traps

| Trap | Correct idea |
| --- | --- |
| "Rerunning a template duplicates resources" | Deployments are idempotent |
| Symbolic name = Azure resource name | The symbolic name exists only in the file; `name:` is the real one |
| Resource API version = model version | The API version is the ARM schema; the model version is in `properties.model.version` |
| Deployments are children of the project | They're children of the **resource** (`parent: aiFoundry`) |
| Deleting the resource group frees the account name | Not until it's **purged** |
| `disableLocalAuth: false` is the secure default | `true` (Entra ID only) is the secure setting |
| `dependsOn` is always required | `parent` and property references create implicit dependencies; use `dependsOn` only to force ordering |

## 8. Key takeaways

1. Bicep is declarative, compiles to ARM JSON, and deployments are idempotent.
2. Foundry = `accounts` (`kind: AIServices`) → child `projects` and child `deployments` (deployments sit on the resource).
3. Key properties: `allowProjectManagement`, `customSubDomainName` (globally unique), `disableLocalAuth`, `SystemAssigned` identity.
4. Outputs (endpoint, deployment name) feed the app's environment variables.
5. Lifecycle: group create → deployment group create → use → group delete → **purge**.
6. Add a role assignment in the template, or token auth fails.

## 9. Practice questions

**Q1.** A pipeline redeploys the same Bicep template on every commit. Nothing in the template changed. What happens?
A. Duplicate resources are created · B. Existing matching resources are left unchanged · C. The deployment fails because the resources exist · D. All resources are recreated

**Q2.** Security policy says the Foundry resource must accept only Entra ID authentication. Which property do you set?
A. `allowProjectManagement: true` · B. `disableLocalAuth: true` · C. `identity: SystemAssigned` · D. `sku: S0`

**Q3.** A template creates two model deployments on one resource, and deployment fails intermittently with a conflict. What fixes it?
A. Put each deployment in a different project · B. Add `dependsOn` so the second deployment waits for the first · C. Change the SKU to S0 · D. Use a newer API version

**Q4.** Code calling the deployed model with `DefaultAzureCredential` gets 401 or 403, even though you're Owner of the resource group. What's missing from the template?
A. An output · B. A data-plane role assignment for your identity · C. `customSubDomainName` · D. Tags

**Answers.**
- **Q1: B.** Idempotent deployments leave matching resources alone.
- **Q2: B.** It disables key auth. C gives the resource an identity but doesn't block keys.
- **Q3: B.** Parallel deployments on one account can conflict; `dependsOn` serializes them. A is wrong because deployments belong to the resource, not projects.
- **Q4: B.** Owner is a control-plane role; calling models needs a data-plane role. (A missing `customSubDomainName` also breaks token auth, but the templates already set it.)
