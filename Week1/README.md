# Week 1: Foundry, identity, responsible AI, model selection

Study order: read each Udemy unit file, then its matching Learn module. The Udemy files skip anything a Learn module already covers and point to it instead.

## Microsoft Learn modules

| File | Module |
| --- | --- |
| [week1-module1-plan-and-prepare-ai-solutions.md](Microsoft%20Learn/week1-module1-plan-and-prepare-ai-solutions.md) | Plan and prepare to develop AI solutions on Azure |
| [week1-module2-select-deploy-evaluate-foundry-models.md](Microsoft%20Learn/week1-module2-select-deploy-evaluate-foundry-models.md) | Select, deploy, and evaluate Microsoft Foundry models |
| [week1-module3-develop-generative-ai-chat-app.md](Microsoft%20Learn/week1-module3-develop-generative-ai-chat-app.md) | Develop a generative AI chat app with Microsoft Foundry |
| [week1-module4-implement-responsible-generative-ai.md](Microsoft%20Learn/week1-module4-implement-responsible-generative-ai.md) | Implement a responsible generative AI solution in Microsoft Foundry |

## Udemy course units (slides + lab, summarized)

| File | Course content | Pairs with |
| --- | --- | --- |
| [week1-udemy-unit1-what-is-an-ai-agent.md](Udemy/week1-udemy-unit1-what-is-an-ai-agent.md) | Unit 1 | Module 1 |
| [week1-udemy-unit2-microsoft-foundry-platform.md](Udemy/week1-udemy-unit2-microsoft-foundry-platform.md) | Unit 2 + Lab 1 (model deployments) | Modules 1, 3 |
| [week1-udemy-special-bicep-deployment.md](Udemy/week1-udemy-special-bicep-deployment.md) | Special Unit: Bicep | Plan.md Azure setup |
| [week1-udemy-unit3-entra-agent-id.md](Udemy/week1-udemy-unit3-entra-agent-id.md) | Unit 3 + Lab 2 (agent deployment) | Module 3 |
| [week1-udemy-unit4-responsible-ai-safety.md](Udemy/week1-udemy-unit4-responsible-ai-safety.md) | Unit 4 + Lab 3 (guardrails) | Module 4 |
| [week1-udemy-unit5-model-selection-llm-vs-slm.md](Udemy/week1-udemy-unit5-model-selection-llm-vs-slm.md) | Unit 5 + Lab 4 (SLM vs LLM) | Module 2 |

## Practice exam

[week1-exam-questions.md](week1-exam-questions.md): 100 questions across all Week 1 content, with a "See Answer" dropdown under each question.

**Legend used in the Udemy files**
- ⚠️ **Check:** the course conflicts with Learn or the labs, or looks wrong.
- ➕ **Added:** not from the course files.

## Where the course and Learn disagree (resolve before the exam)

1. **Foundry hierarchy:** the course uses Hub → Project; Learn and the labs use Foundry resource → Projects (Unit 2 §2).
2. **Severity scale:** the course uses 0–6 with "above 3"; Learn uses four levels, safe/low/medium/high (Unit 4 §2).
3. **Profanity, protected material, indirect attack:** Learn says these are "not filter categories"; Lab 3 configures them as filters (Unit 4 §4).
4. **"Deploying reserves a dedicated copy":** only true for Provisioned (Unit 2 §4, Unit 5 §7).
5. **Capacity:** the lab comments say requests per minute; it's actually about 1K TPM per unit (Unit 5 §8).
