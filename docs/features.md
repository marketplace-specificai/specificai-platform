# Feature availability

The platform's features, the chart version each first shipped in,
and its cloud availability — generated from the release catalog for
platform version **4.18.4**.

**Clouds** reads as follows:

- **All clouds** — available on AWS, Azure, and GCP.
- **Partial** — available on a subset of the supported clouds; ask in
  your [support channel](support.md) whether yours is covered.
- **On request** — contact us through your [support channel](support.md).

A version older than the [changelog](changelog.md)'s first entry
means the feature predates the current platform generation and is
available everywhere the platform installs.

## Training and evaluation

Since **3.9.1** · Clouds: **All clouds**

| Feature | Since | Clouds |
|---|---|---|
| Classification task type | 3.9.1 | All clouds |
| NER task type | 3.9.1 | All clouds |
| Summarization task type | 3.9.1 | All clouds |
| Generative base model selection | 4.9.0 | Partial |
| ↳ Base model selection for classification and NER | 4.14.0 | On request |
| Agentic task (Autonomy Level 2-4) | 4.14.0 | On request |
| ↳ Trajectory generation for agentic datasets | 4.14.0 | On request |
| ↳ Agent Capabilities tab (tools, unpublished changes, test calls) | 4.18.0 | On request |
| Agentic evaluation (ADK harness + trajectory metrics) | 4.14.0 | Partial |
| ↳ Agentic Metrics section, trajectory samples and agentic SDK / MCP flow | 4.16.0 | Partial |
| ↳ Agentic harness in the SDKs (run a trained agent with your own tools) | 4.17.0 | On request |
| Evaluation output cleanup ("When evaluating") | 4.11.0 | On request |
| Subtasks | 3.9.1 | All clouds |
| ↳ Smart stratification for multi-task datasets | 3.9.1 | All clouds |
| ↳ Multiple tasks in single model | 3.9.1 | All clouds |
| Improved classification | 3.9.1 | All clouds |
| Soft-label (distillation) training from teacher probabilities | 4.9.0 | On request |
| Per-label confidence threshold tuning | 3.9.1 | All clouds |
| Per-entity-type confidence threshold tuning | 4.0.0 | All clouds |
| CPU and GPU training and evaluation | 3.9.1 | All clouds |
| Default training hardware from account settings | 3.9.1 | All clouds |
| Training GPU SKUs by task | 3.9.1 | All clouds |
| ↳ Encoder training GPUs | 3.9.1 | All clouds |
| ↳ Decoder training GPUs | 3.9.1 | All clouds |
| Evaluation GPU SKUs by task | 3.9.1 | All clouds |
| ↳ Encoder evaluation GPUs | 3.9.1 | All clouds |
| ↳ Decoder evaluation GPUs | 3.9.1 | All clouds |
| Re-evaluation after data changes | 3.9.1 | All clouds |
| Continue finetuning | 4.18.0 | Partial |
| Serving-performance evaluation | 4.1.2 | Partial |
| Versions Diff modal | 4.1.1 | All clouds |

## Data preparation

Since **3.9.1** · Clouds: **All clouds**

| Feature | Since | Clouds |
|---|---|---|
| Auto-labeling unlabeled datasets | 3.9.1 | All clouds |
| Data generation | 3.9.1 | All clouds |
| Retrieval Agent | 4.0.0 | All clouds |
| Online data search (Hugging Face) | 3.9.1 | All clouds |
| Hugging Face connection (per-user, encrypted token) | 4.16.0 | Partial |
| Export to Hugging Face | 4.16.0 | Partial |
| Manual upload (CSV, JSON, JSONL, Parquet) | 3.9.1 | All clouds |
| Upload preview insights | 4.18.0 | All clouds |
| Link existing datasets across tasks | 3.9.1 | All clouds |
| Task data export | 3.9.1 | All clouds |
| Task samples archiving | 3.9.1 | All clouds |
| Auto-split benchmark from a single dataset | 3.9.1 | All clouds |

## Exploration

Since **3.9.1** · Clouds: **All clouds**

| Feature | Since | Clouds |
|---|---|---|
| Playground for encoder models | 3.9.1 | All clouds |
| Playground for testing generation models | 3.9.1 | All clouds |
| Playground GPU inference (summarization / vLLM) | 3.9.1 | All clouds |

## Inference

Since **3.9.1** · Clouds: **All clouds**

| Feature | Since | Clouds |
|---|---|---|
| Deploy encoder models on Triton | 3.9.1 | All clouds |
| Deploy summarization and content generation on vLLM | 4.16.0 | On request |
| Model export after training | 3.9.1 | All clouds |
| Inference tracing (SDK request and response) | 3.9.1 | All clouds |
| Inference monitoring (Inference & Monitoring tab) | 4.15.0 | Partial |

## Model providers

Since **3.9.1** · Clouds: **All clouds**

| Feature | Since | Clouds |
|---|---|---|
| Native third-party providers | 3.9.1 | All clouds |
| ↳ OpenAI | 3.9.1 | All clouds |
| ↳ Google | 3.9.1 | All clouds |
| ↳ Anthropic | 3.9.1 | All clouds |
| ↳ TypeSafe AI (Jev) | 4.9.0 | On request |
| Cloud provider model services | 3.9.1 | All clouds |
| ↳ Amazon Bedrock | 3.9.1 | Partial |
| ↳ Google Vertex AI | 3.9.1 | Partial |
| ↳ Azure AI (OpenAI project and Foundry project) | 3.9.1 | Partial |

## Infrastructure

Since **3.9.1** · Clouds: **All clouds**

| Feature | Since | Clouds |
|---|---|---|
| Coralogix logging | 3.9.1 | All clouds |
| FullStory browser analytics | 3.9.1 | All clouds |
| W&B model training analytics | 3.9.1 | All clouds |
| Okta OIDC login | 4.2.0 | Partial |
| Batch API architecture (caller / poller / fetcher split) | 4.14.0 | On request |
| Arena customer clients vs internal environments | 4.8.1 | All clouds |
| Generated customer values templates and required-values reference | 4.14.0 | On request |
| Traefik on the Kubernetes Ingress API | 4.14.1 | Partial |

## SaaS Plans & Billing (Stripe)

Since **4.14.0** · Clouds: **Partial**

| Feature | Since | Clouds |
|---|---|---|
| Starter free usage ($20 token balance, floor gate, Add tokens) | 4.14.0 | On request |
| Free / Pro tag in the avatar menu | 4.14.0 | Partial |
| Platform coupons (god-issued prepaid credit) | 4.15.0 | On request |
| Upgrading to Pro dialog (in-place credit purchase) | 4.15.0 | On request |

## Platform roles and Creator requests

Since **4.14.0** · Clouds: **Partial**

## Waiting list (public landing, questionnaire, god review tab)

Since **4.14.0** · Clouds: **Partial**

## MCP server for AI agents

Since **4.15.0** · Clouds: **On request**

## Give us Feedback (ClickUp)

Since **4.14.0** · Clouds: **On request**

## Guided tours (demo tour, wizard guides, task-management tour)

Since **4.15.0** · Clouds: **On request**

## Spark chat assistant in the model creation wizard

Since **4.15.0** · Clouds: **On request**

## SaaS task-type and autonomy gating with "Contact us" intents (ClickUp)

Since **4.14.0** · Clouds: **On request**

| Feature | Since | Clouds |
|---|---|---|
| Per-workspace task-type and autonomy enablement (Admin Console) | 4.15.0 | On request |

## Workspaces, Memberships & Invitations (Phase 3 + 4)

Since **4.14.0** · Clouds: **Partial**

| Feature | Since | Clouds |
|---|---|---|
| Discover Workspaces page and join requests | 4.15.0 | Partial |
| Company-email onboarding (domain-named workspace) and the Discover Workspaces modal | 4.17.0 | On request |
| Settings -> Workspace tab (logo, name, owner Danger Zone) | 4.14.0 | Partial |
| Settings -> Profile tab and self-service account deletion | 4.15.0 | On request |
