# 2. Evidence Review: Model Routing for a Cost-Aware LLM Gateway

*Draft v2 · December 2026 · replaces the earlier literature review and competitors review (both still in Git history)*

Triage is an LLM gateway that routes each request to the cheapest model that is good enough. An evaluation harness proves that the savings do not cost quality. This review collects the evidence behind the project's main decisions. Every source is tied to a decision it supports or changes.

## 2.1 Scope and search approach

**Decisions the review must inform**
- **D1.** Is per-request routing worth building?
- **D2.** Which routing strategies should be compared?
- **D3.** What do existing products already do, and what is left to contribute?
- **D4.** How should routing be measured fairly on a small budget?
- **D5.** How does routing interact with prompt caching at the provider?
- **D6.** Should Hebrew and Russian traffic be included?

**Sources.**
- Research papers: methods and measured results.
- Official product documentation: what existing routers actually do.
- Benchmarks: evaluation design.
- One news report: Jev, a new product with no papers yet.

Search terms combined the task with the method, for example "LLM routing kNN", "LLM router benchmark", "LLM cascade cost", "prompt caching routing", "tokenizer unfairness languages". The original paper or documentation page was opened for every source, not only the search snippet. All sources were accessed in November–December 2026.

**Boundaries.** The review covers routing between general-purpose chat models served through APIs. It excludes:
- training models;
- serving-side optimisations;
- routing of requests that carry tool definitions, which is out of scope for the project.

## 2.2 Findings by theme

**A. Routing saves money, but the size of the saving depends on the setting (D1).**
- RouteLLM (Ong et al., 2025) learns a router between one strong and one weak model. It reports more than 2× cost reduction on MT-Bench, MMLU and GSM8K without a significant quality loss, measured against a random router at the same cost.
- FrugalGPT (Chen et al., 2024) calls models from cheapest to most expensive (a *cascade*) and stops when a learned scorer accepts the answer. It reports up to 98% lower cost at the quality of the best single model.
- Tryage (Hari et al., 2023) frames routing as *triage*: a router that sends each prompt to the most suitable model [22]. The project's name borrows the same metaphor.
- RouterBench (Hu et al., 2024) shows that the cost of comparable quality often varies 2–5× between models.

The direction is well supported, but these numbers come from the authors' own benchmarks and model pairs. Triage has to measure the saving on its own workload.

**B. Simple routers are hard to beat (D2).**
- **Simple kNN is competitive.** A tuned kNN router on prompt embeddings matches or beats many complex learned routers. It needs fewer training examples and decides in under a millisecond (Li, 2025).
- **Most routers end up close together.** Across 21 methods most routers converge to a narrow accuracy band, and kNN stays competitive (Lu et al., 2026).
- **Many routers do not beat the best single model, and a small embedding model is enough.** Under a unified evaluation several published routers fail to beat simply using the best single model. Swapping a large embedding model for a small one changes results by only 1–2 points (LLMRouterBench, Li et al., 2026).
- **Rule scoring can be no better than chance.** In LiteLLM's own benchmark, a rule-based complexity scorer was close to random at separating easy prompts from hard ones (ROC AUC 0.524) and did not clearly beat a cost-matched random-shuffle control. An embedding-based router did beat that control.

So a small learned router (kNN or logistic regression) is the main candidate, rules are a baseline, and every strategy must beat **trivial baselines**.

**C. Existing products already offer routing (D3).**
- **OpenRouter Auto Router.** A lightweight classifier assigns one of about 30 task types, and the service picks a model by usage data and the user's cost tier, with no router fee.
- **Not Diamond.** It trains a custom router from the customer's own evaluation scores. This is the same idea as Triage's learned router, offered as a hosted service.
- **LiteLLM Auto Routing** (open source, beta) already combines:
  - a heuristic scorer;
  - an LLM classifier;
  - a **Jev classifier**;
  - keyword rules;
  - **session affinity** (see theme F).
- **NVIDIA NeMo Switchyard** (open source, Rust, released autumn 2026) is the closest system to this project. It is an OpenAI- and Anthropic-compatible proxy with typed, composable routers:
  - passthrough and random;
  - an LLM classifier that picks a weak or a strong tier;
  - a "stage" router that uses signals already in the conversation;
  - an escalation mode: every turn goes to the weak tier first, and a judge decides whether to resend it to the strong tier.

  Its Prometheus metrics **separate routing overhead from model latency**, per model and tier [21].

So Triage's value is not product novelty. It is an **open, controlled comparison** of these strategy families on one workload, plus an end-to-end implementation the author can defend.

**D. Zero-shot classifiers as routers (D2).** Jev (TypeSafe AI, autumn 2026) is a decision-only model: it returns a probability over given options instead of generating text.
- **Vendor claims:** 70–500 ms latency, USD 0.042 per million input tokens and a 32k-token context. It is documented as weak at counting and arithmetic.
- **Outside evidence:** only user reports so far (InfoQ, 2026).

Jev needs no training data, so it sits naturally between rules and a learned router, but its routing accuracy and latency must be measured, not assumed.

**E. Measuring fairly on a small budget (D4).**
- **Response matrix.** LiteLLM's benchmark and RouterBench have each model answer every prompt once. All strategies are then scored by choosing from this stored *response matrix*, which makes comparisons paired and makes extra strategies free to test.
- **Judge bias.** LLM judges agree with humans above 80% but show position and verbosity bias (Zheng et al., 2023). In the LiteLLM benchmark the judge contradicted itself on 32% of pairs when the answer order was swapped.
- **Statistics.** Miller (2024) recommends paired per-question differences with error bars and power analysis.

**F. Routing interacts with provider prompt caching (D5).**
- **Caching discount.** OpenAI and Anthropic cache the unchanged prefix of a prompt (tool definitions, system prompt, earlier messages) and bill it at a large discount. Anthropic bills cache reads at 0.1× the input price. Any change to the prefix breaks the cache.
- **Session pinning.** OpenRouter pins the chosen model for a known session, and LiteLLM's session affinity exists for the same reason.

Switching models between turns of one conversation therefore throws away the cache. In long conversations this can make per-request routing cost more than it saves.

**G. Non-English traffic (D6).** The same text can need up to 15× more tokens in another language. This difference starts at the tokenizer and persists even in multilingual tokenizers (Petrov et al., 2023). A router tuned on English may misjudge Hebrew and Russian, and the cost side differs per language.

**H. Gateway reliability.** Retries are only safe when operations are idempotent, and they should use exponential backoff with jitter (Stripe, idempotency article).

## 2.3 Evidence table

| Source | Relevant evidence | Limitation | Project implication |
|---|---|---|---|
| RouteLLM [1] | >2× saving; strong/weak router generalises to new model pairs | English benchmarks; 2024 models | Strong/weak framing; random baseline at matched cost |
| FrugalGPT [2] | Cascade, up to 98% saving | Needs a trained stop scorer | Cascade stays optional |
| RouterBench [3] | Precomputed outputs; 2–5× cost spread | Older models | Response-matrix method |
| Li, kNN [4] | kNN matches complex routers; sub-ms | Single-author preprint | kNN as main learned strategy |
| Routing Plateau [5] | 21 routers in a narrow band | Preprint | No complex routers |
| LLMRouterBench [6] | Routers often ≈ best single model; small embeddings suffice | Preprint | Small embedding model; always-strong baseline |
| LiteLLM benchmark [13] | Rule scorer ≈ random (AUC 0.524); judge order-inconsistent on 32% | Vendor test; one model family; 300 prompts | Rules = baseline; judge in both orders; verifiable tasks |
| LiteLLM, OpenRouter, Not Diamond docs [12, 14, 16] | Rules, LLM, Jev and learned routers already offered; session pinning | No published router latency or method | Contribution = controlled comparison |
| NVIDIA Switchyard [21] | Typed routers incl. random and escalation; metrics split routing overhead from model latency | Tooling, not a published comparison with baselines | Closest reference design; borrow its metric split |
| Jev, InfoQ [19] | Typed probabilities; vendor latency 70–500 ms; cheap | Vendor and anecdotal | Zero-shot strategy, measured by us |
| Zheng et al. [7], Miller [8] | Judge bias; paired statistics | Not routing-specific | Validated judge; paired CIs in the harness |
| Prompt-caching docs [15, 17, 18] | Large prefix discount; broken by any change | Prices change | Sticky routing; report cost with caching |
| Petrov et al. [9] | Up to 15× token gap between languages | 2023 tokenizers | Optional Hebrew/Russian question |
| Stripe [20] | Idempotent retries with jittered backoff | Payments context | Adapter retry policy, unique trial keys |

## 2.4 Synthesis

**Where the sources agree.**
- Routing between cheap and strong models can save a lot.
- The choice of router matters less than expected: three independent evaluations find simple similarity-based routers about as good as complex ones.

**Where they disagree.**
- **Size of the savings.** Papers report large savings on their own benchmarks, while unified evaluations find many routers barely beat the best single model. The difference is the setting: the model pair, the task mix, and above all the baseline.
- **Rules.** Every gateway offers rule-based routing, yet the one controlled test found it near random.

**What this means for Triage.**
- **Contribution.** The defensible contribution is not a new router but a **fair comparison on one workload**:
  - the same response matrix for every strategy;
  - trivial baselines;
  - paired statistics;
  - honest accounting of the router's own cost and of provider caching.
- **Strategies.** The three planned strategies cover the main families found:
  - rules: no data, transparent;
  - learned kNN or logistic regression: needs evaluation data;
  - Jev zero-shot: no data.

  A cascade is a fourth family and stays optional.

## 2.5 Contribution and baseline

- **Question.** On a fixed workload, which routing strategy gives the best cost-vs-quality trade-off once the router's own latency and cost and provider caching are counted? And how much labelled data does the learned router need to beat the zero-shot one?
- **Gap.** The published comparisons have three gaps:
  - router overhead is measured by some tools (Switchyard exposes it as a metric [21]), but no published comparison reports it next to quality against baselines;
  - academic benchmarks have no gateway and no caching;
  - none found includes Jev or a kNN router trained on the operator's own evaluation labels.
- **Baselines.**
  - Always-strong model: the quality reference.
  - Always-cheap model: the cost reference.
  - Random routing with the same share of strong-model calls: the "better than chance" check.
- **Fair conditions.** All strategies use the same dataset version, response matrix and graders.
- **Refutable hypothesis.** A learned kNN router beats rules and the random control at equal cost. The hypothesis fails if its quality at matched cost is not significantly better than the random control.

## 2.6 Implications and limitations

**Decisions now fixed.**
- A small embedding model is used for the learned router.
- Datasets with verifiable answers are preferred. Where an LLM judge is needed, it is run in both answer orders and checked against human labels on a sample.
- Results are reported as paired differences with 95% confidence intervals.
- The router's latency and cost are first-class metrics.

**Still uncertain.**
- **Datasets.** Which public datasets match chat, Q&A and RAG traffic and still have verifiable answers. Candidates: MMLU-Pro, GSM8K or MATH, and WildChat for open chat.
- **Non-English data.** Whether labelled Hebrew and Russian data exists.
- **Jev.** Its real latency from Israel.
- **How long results stay valid.** Every result will be tied to a dated model list and price table.
- **Own response cache.** Whether a gateway-side response cache adds anything. Earlier work (vCache, ICLR 2026; MeanCache, IPDPS 2025) shows that semantic caches with fixed similarity thresholds give unpredictable false hits, so the cache stays a "Could" item.

## 2.7 Exit check: which decision changed because of the evidence?

1. **Sticky routing.**
   - *Before:* every request was to be routed independently.
   - *Evidence:* the provider caching documentation [17, 18] shows that the repeated prefix is billed far cheaper only while it stays identical for the same model, and OpenRouter and LiteLLM pin sessions for this reason [12, 14].
   - *Next step:* add session-level routing to the detailed design (document 5), and report experiment costs with and without cached-token pricing.
2. **Baselines.**
   - *Before:* the plan compared the strategies only with each other.
   - *Evidence:* the LiteLLM benchmark found a popular rule scorer near random [13], and LLMRouterBench found several routers no better than the best single model [6].
   - *Next step:* add always-cheap, always-strong and random-at-matched-cost baselines to the acceptance criteria in the requirements (document 4).

## 2.8 References

All accessed November–December 2026.

1. Ong, I., Almahairi, A., Wu, V., Chiang, W.-L., Wu, T., Gonzalez, J. E., Kadous, M. W., Stoica, I. "RouteLLM: Learning to Route LLMs with Preference Data." ICLR 2025. https://arxiv.org/abs/2406.18665
2. Chen, L., Zaharia, M., Zou, J. "FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance." TMLR, 2024. https://arxiv.org/abs/2305.05176
3. Hu, Q. J., Bieker, J., Li, X., et al. "RouterBench: A Benchmark for Multi-LLM Routing System." arXiv:2403.12031, 2024. https://arxiv.org/abs/2403.12031
4. Li, Y. "Rethinking Predictive Modeling for LLM Routing: When Simple kNN Beats Complex Learned Routers." arXiv:2505.12601, 2025. https://arxiv.org/abs/2505.12601
5. Lu, Y., Zhang, Q., Zhang, S., et al. "The Routing Plateau: Understanding and Breaking the Accuracy Limits of LLM Routers." arXiv:2606.07587, 2026. https://arxiv.org/abs/2606.07587
6. Li, H., Zhang, Y., Guo, Z., et al. "LLMRouterBench: A Massive Benchmark and Unified Framework for LLM Routing." arXiv:2601.07206, 2026. https://arxiv.org/abs/2601.07206
7. Zheng, L., et al. "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena." NeurIPS 2023. https://arxiv.org/abs/2306.05685
8. Miller, E. "Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations." arXiv:2411.00640, 2024. https://arxiv.org/abs/2411.00640
9. Petrov, A., La Malfa, E., Torr, P. H. S., Bibi, A. "Language Model Tokenizers Introduce Unfairness Between Languages." NeurIPS 2023. https://arxiv.org/abs/2305.15425
10. Schroeder, L. G., et al. "vCache: Verified Semantic Prompt Caching." ICLR 2026. https://arxiv.org/abs/2502.03771
11. Gill, W., et al. "MeanCache: User-Centric Semantic Caching for LLM Web Services." IPDPS 2025. https://arxiv.org/abs/2403.02694
12. LiteLLM. "Auto Routing (beta)." https://docs.litellm.ai/docs/proxy/auto_routing
13. LiteLLM. "Auto Routing Benchmark: Cost Ladders." https://docs.litellm.ai/docs/proxy/auto_routing_benchmark
14. OpenRouter. "Auto Router." https://openrouter.ai/docs/guides/routing/routers/auto-router
15. OpenRouter. "Prompt Caching." https://openrouter.ai/docs/guides/best-practices/prompt-caching
16. Not Diamond. "Training a custom router." https://docs.notdiamond.ai/docs/router-training-quickstart
17. OpenAI. "Prompt caching." https://developers.openai.com/api/docs/guides/prompt-caching
18. Anthropic. "Prompt caching." https://platform.claude.com/docs/en/build-with-claude/prompt-caching
19. InfoQ. "TypeSafe AI Releases Jev: A Decision-Only Model That Returns Typed Probabilities Instead of Text." 2026. https://www.infoq.com/news/2026/10/typesafe-ai-jev-released
20. Leach, B. "Designing robust and predictable APIs with idempotency." Stripe Engineering Blog. https://stripe.com/blog/idempotency
21. NVIDIA. "NeMo Switchyard." GitHub repository and documentation, 2026. https://github.com/NVIDIA-NeMo/Switchyard
22. Hari, S. N., et al. "Tryage: Real-time, intelligent Routing of User Prompts to Large Language Models." arXiv:2308.11601, 2023. https://arxiv.org/abs/2308.11601
