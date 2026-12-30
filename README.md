# CCDV-F Study Guide: Claude Certified Developer – Foundations

A free, open study guide for the **Claude Certified Developer – Foundations (CCDV-F)** exam. It covers every domain and topic in the official exam guide as a checklist, lists the facts worth memorizing, and links each topic to a full lesson.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide), where a free account opens every lesson, with [explained practice questions](https://www.savemycert.com/practice/claude-certified-developer-foundations/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide) every day and one free 10-question timed mock. Unlimited practice and full-length [mock exams](https://www.savemycert.com/mocks/claude-certified-developer-foundations/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide) are a one-time paid upgrade.

## Contents

- [What is free and what is paid for CCDV-F](#what-is-free-and-what-is-paid-for-ccdv-f)
- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Agents and Workflows](#domain-1-agents-and-workflows)
  - [Domain 2: Applications and Integration](#domain-2-applications-and-integration)
  - [Domain 3: Claude Code](#domain-3-claude-code)
  - [Domain 4: Eval, Testing, and Debugging](#domain-4-eval-testing-and-debugging)
  - [Domain 5: Model Selection and Optimization](#domain-5-model-selection-and-optimization)
  - [Domain 6: Prompt and Context Engineering](#domain-6-prompt-and-context-engineering)
  - [Domain 7: Security and Safety](#domain-7-security-and-safety)
  - [Domain 8: Tools and MCP](#domain-8-tools-and-mcp)
- [How to study for CCDV-F](#how-to-study-for-ccdv-f)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## What is free and what is paid for CCDV-F

- **In this repo:** 20 original [sample questions](sample-questions.md), with every option explained.
- **On SaveMyCert, no account:** [25 sample questions](https://www.savemycert.com/practice/claude-certified-developer-foundations/sample-questions/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide) with every option explained, plus 2 more practice questions a day.
- **Free account:** every lesson, 5 practice questions a day and one 10-question timed mock.
- **Pro, $29 once:** unlimited practice and full-length mocks. You pay once for this exam. It is not a subscription.

These questions follow the CCDV-F [exam guide, version 1.1](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf), in effect since December 7, 2026. None are copied from the real exam.

## Exam at a glance

| | |
|---|---|
| Exam code | CCDV-F |
| Level | Associate |
| Questions | 70 (60 scored) |
| Time limit | 120 min |
| Passing score | 720/1000 |
| Format | Scenario-based multiple choice |
| Exam fee | $125 |
| Valid for | 12 months |

Exam details change. Always confirm them in the official [Claude Certified Developer – Foundations (CCDV-F) exam guide, v1.1](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf) from Anthropic.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Agents and Workflows](#domain-1-agents-and-workflows) | 17% | 3 |
| 2 | [Applications and Integration](#domain-2-applications-and-integration) | 20% | 4 |
| 3 | [Claude Code](#domain-3-claude-code) | 8% | 2 |
| 4 | [Eval, Testing, and Debugging](#domain-4-eval-testing-and-debugging) | 10% | 2 |
| 5 | [Model Selection and Optimization](#domain-5-model-selection-and-optimization) | 12% | 3 |
| 6 | [Prompt and Context Engineering](#domain-6-prompt-and-context-engineering) | 15% | 4 |
| 7 | [Security and Safety](#domain-7-security-and-safety) | 8% | 3 |
| 8 | [Tools and MCP](#domain-8-tools-and-mcp) | 10% | 3 |

That is 8 domains and 24 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the full lesson. Lesson overviews are open to everyone, and a free account opens the complete notes.

### Domain 1: Agents and Workflows

**Weight: 17%.** Workflow versus agentic architectures, orchestrator and subagent decomposition, self-hosted harnesses versus managed agent runtimes, Agent SDK definitions and hooks that enforce required actions, and diagnosing misbehaving agents from traces.

- [ ] **Architecture and Runtime Selection**
  <br>Deciding whether a fixed workflow or an agent fits the business requirements, error tolerance and audit constraints; choosing how to split work between an orchestrator and subagents; and choosing where it runs — a self-hosted harness or a managed, sandboxed agent runtime such as Claude Managed Agents.
  - 📖 Lesson: [CCDV-F Architecture and Runtime Selection: Workflow vs Agent, Subagents and Claude Managed Agents](https://www.savemycert.com/revision/claude-certified-developer-foundations/ccdv-f-workflow-vs-agent-architecture-managed-agents/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: A workflow fixes the path in code; an agent lets Claude choose its steps and tools and decide when it is done. Several calls, routing on a model's label or sending tool definitions do not make a system an agent.
  - Must know: Fixed, repeatable steps favour a workflow; open-ended problems whose steps cannot be predicted favour an agent.
- [ ] **Agent SDK Construction and Hooks**
  <br>Writing and correcting Claude Agent SDK agent definitions, custom agent loops and harnesses, and hook configurations, so that actions the application requires run every time instead of being left to the model’s discretion.
  - 📖 Lesson: [CCDV-F Agent SDK Construction and Hooks: Hooks, Permissions, Agent Definitions and Custom Loops](https://www.savemycert.com/revision/claude-certified-developer-foundations/ccdv-f-agent-sdk-agents-harnesses-and-hooks/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: If an action must happen every time, run it in a hook; rewording a prompt, repeating a rule or adding a tool the model must remember lowers misses but never removes them.
  - Must know: Matchers test tool names only (MCP tools are mcp____); check arguments inside the callback and guard every route, including Bash.
- [ ] **Agent Pattern Diagnosis**
  <br>Reading a trace or a description of an agent that misbehaves, naming the missing or misapplied pattern — tool-use loop termination, subagent isolation, memory or context-window management — and choosing the pattern that corrects it.
  - 📖 Lesson: [CCDV-F Agent Pattern Diagnosis: Loop Termination, Subagent Isolation, Memory and Context Management](https://www.savemycert.com/revision/claude-certified-developer-foundations/diagnosing-claude-agents-loop-termination-context/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: stop_reason, not the reply text, controls the loop: continue on tool_use, finish on end_turn, and give pause_turn, max_tokens and refusal their own branches.
  - Must know: pause_turn is continued by resending the response as an assistant turn with the same tools; a tool_use cut off by max_tokens is never run but retried with a higher limit.

### Domain 2: Applications and Integration

**Weight: 20%.** Messages API mechanics in application code, how instructions and content behave across surfaces and the application boundary, configuration and SDLC integration, and resilient integration code that follows the documented error semantics.

- [ ] **Messages API Mechanics**
  <br>Message structure, tool use, streaming, vision, thinking, prompt caching, structured output and stop reasons applied in application code and API requests to get the intended behaviour, and choosing between realtime and batch processing.
  - 📖 Lesson: [CCDV-F Messages API Mechanics: Tool Use, Streaming, Caching, Stop Reasons and Batches](https://www.savemycert.com/revision/claude-certified-developer-foundations/ccdv-f-messages-api-tool-use-streaming-stop-reasons/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: The Messages API is stateless: resend system, tools and the full history on every request, from shared storage in a multi-server app.
  - Must know: Append response.content unchanged as the assistant turn: tool_use ids, thinking blocks with signatures and server tool blocks all matter on the next request.
- [ ] **Application Boundary and Surface Behavior**
  <br>How Claude interprets instructions on different surfaces, what content crosses the application boundary, and whether a design’s schema and session decisions meet the stated requirements.
  - 📖 Lesson: [CCDV-F Application Boundary and Surface Behavior: System Prompts, Sessions, Data Boundaries and Schemas](https://www.savemycert.com/revision/claude-certified-developer-foundations/claude-application-boundary-and-surface-behavior/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: The Claude apps' system prompt never reaches the API: an API app sends only the persona, rules and facts (such as the date) it writes itself.
  - Must know: With no systemPrompt the Agent SDK sends a minimal prompt without the claude_code preset's safety text; claude -p uses the Claude Code prompt. Non-coding agents get a custom prompt that carries its own safety rules.
- [ ] **Configuration and SDLC Integration**
  <br>Reading configuration artifacts and SDLC context — CLAUDE.md files, settings.json, model version pinning, prompt versioning, plugin dependencies and CI integration — to determine the correct configuration, and how a configuration change affects each environment.
  - 📖 Lesson: [CCDV-F Configuration and SDLC Integration: Settings Scopes, Model Pinning, Agent Versions, Plugins and CI](https://www.savemycert.com/revision/claude-certified-developer-foundations/ccdv-f-claude-config-settings-model-pinning-ci/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: Team rules go in the committed .claude/settings.json, personal rules for one repository in .claude/settings.local.json, personal rules everywhere in ~/.claude/settings.json; managed settings come only from the organization.
  - Must know: Single-value keys come from the highest source: managed, --settings, local project, shared project, user. Permission lists merge and deny is checked first; managed availableModels, fallbackModel chains, modelPicker and modelSettings follow their own rules, and the lowest maxEffortLevel cap from any scope applies.
- [ ] **Integration Resilience**
  <br>Finding the defect in failing or degraded integration code from its error output and correcting it in line with the documented API error semantics: mishandled streaming events and terminal events, retry and fallback logic that does not tell rate limits, overload, invalid requests and timeouts apart, and faulty multi-format ingestion through the Files API.
  - 📖 Lesson: [CCDV-F Integration Resilience: Claude API Errors, Retries, Streaming Failures and Files API Ingestion](https://www.savemycert.com/revision/claude-certified-developer-foundations/claude-api-error-handling-retries-streaming-files/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: Branch on the most specific signal: error_code where present, then error.type, then HTTP status; never match on the message text, and log the request-id on every failure.
  - Must know: Retry only transient errors (rate-limit 429s, 529, 500, timeouts); 400, 401, 403, 404 and 413 fail identically on every attempt and on every fallback model.

### Domain 3: Claude Code

**Weight: 8%.** Operating Claude Code across its surfaces — sessions, the CLAUDE.md hierarchy, settings, permission modes, headless and streaming modes, built-in commands — and choosing, authoring and packaging the right extension.

- [ ] **Claude Code Operation**
  <br>Using Claude Code correctly on the CLI, desktop, IDE, web and mobile: session management, the CLAUDE.md hierarchy and precedence, settings.json, permission modes, headless and streaming modes, and the built-in commands.
  - 📖 Lesson: [CCDV-F Claude Code Operation: Sessions, CLAUDE.md, Settings, Permission Modes and Headless Mode](https://www.savemycert.com/revision/claude-certified-developer-foundations/claude-code-claude-md-settings-permissions-headless/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: Remote Control keeps execution on your machine and makes web or mobile a window into it; cloud sessions run on a fresh clone without your ~/.claude files, gitignored files or uncommitted changes.
  - Must know: --cloud starts a new cloud session, --teleport pulls a cloud session into the terminal (clean tree, same repository, claude.ai sign-in), and /desktop continues the current session in the Desktop app.
- [ ] **Claude Code Customization and Extension**
  <br>Matching a repeatable team workflow to the extension that fits it — a Skill, plugin, rules file, hook, subagent or slash command — then authoring it and packaging it for distribution.
  - 📖 Lesson: [CCDV-F Claude Code Customization: Skills, Rules, Hooks, Subagents and Plugins](https://www.savemycert.com/revision/claude-certified-developer-foundations/claude-code-skills-plugins-hooks-subagents/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: Always-true facts go in CLAUDE.md; procedures and reference used sometimes go in a skill; guidance for certain files goes in a rules file with paths; anything that must happen every time is a hook.
  - Must know: Keep CLAUDE.md under about 200 lines. @path imports, unscoped rules and SessionStart hook output still load in every session; only skills and path-scoped rules load on demand.

### Domain 4: Eval, Testing, and Debugging

**Weight: 10%.** Evaluations that measure a stated quality goal — LLM-as-judge harnesses calibrated against human labels, golden sets, regression and behavioural checks — and diagnosing failure modes from traces.

- [ ] **Evaluation Design**
  <br>Building an evaluation that measures a stated quality goal for a Claude application or component — an LLM-as-judge harness calibrated against human-labelled data, golden sets, regression tests and behavioural checks — and choosing metrics you can defend.
  - 📖 Lesson: [CCDV-F Evaluation Design: Success Criteria, Calibrated LLM Judges, Golden Sets and Defensible Metrics](https://www.savemycert.com/revision/claude-certified-developer-foundations/ccdv-f-evaluation-design-llm-judge-golden-sets/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: A success criterion names a metric, the test volume and a threshold; most goals need several criteria, each with its own grader and bar.
  - Must know: Use code wherever a rule decides (normalised match, schema, parsed numbers, database state), an LLM judge for nuanced judgements, humans for calibration and adjudication.
- [ ] **Failure-Mode Diagnosis**
  <br>Naming the failure mode in a trace excerpt or reproduction — hallucination, refusal, under-acting, context loss, format drift or inconsistent output — working out whether it comes from the integration layer or the model output, and choosing a recovery that fixes the cause, not the symptom.
  - 📖 Lesson: [CCDV-F Failure-Mode Diagnosis: Hallucination, Refusal, Under-Acting, Context Loss, Format Drift and Inconsistent Output](https://www.savemycert.com/revision/claude-certified-developer-foundations/diagnosing-claude-failure-modes-hallucination-refusal/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: Log the full request body as sent (after every middleware), the raw response and the request-id; compare what was sent, what came back and what the user saw.
  - Must know: Reproduce with the exact logged payload, several times, then change one part at a time; a hand-typed approximation drops the context that caused the failure.

### Domain 5: Model Selection and Optimization

**Weight: 12%.** Tokens, context windows, sampling and model options such as adaptive thinking and effort; choosing model tiers and planning for model releases; and diagnosing and cutting cost with caching, batching and token budgets.

- [ ] **Generation Mechanics and Model Options**
  <br>Using what you know about tokens, context windows, sampling and non-determinism, and model options such as adaptive thinking and effort levels, to predict, explain and control a behaviour you observe.
  - 📖 Lesson: [CCDV-F Generation Mechanics: Tokens, Context Windows, Non-Determinism, Adaptive Thinking and Effort](https://www.savemycert.com/revision/claude-certified-developer-foundations/claude-tokens-context-windows-adaptive-thinking-effort/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: Count a request with count_tokens on the model you will send it to, including system prompt and tools; character or word ratios are estimates for one kind of text.
  - Must know: Models from Opus 4.7 on tokenize the same text into about 1 to 1.35 times as many tokens: re-baseline counts, max_tokens and context budgets after migrating, and compare cost per request.
- [ ] **Model Tier Selection and Release Planning**
  <br>Weighing model tiers on quality, latency and cost against the task and its binding constraints, justifying the choice, and planning for behaviour changes across model releases with regression evaluations.
  - 📖 Lesson: [CCDV-F Model Tier Selection and Release Planning: Binding Constraints, Effort, Routing, Fast Mode and Regression Evals](https://www.savemycert.com/revision/claude-certified-developer-foundations/ccdv-f-claude-model-tier-selection-release-planning/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: Treat quality, latency, budget and compliance as pass/fail gates: drop every configuration that fails one, then pick the cheapest survivor; extra score above the bar is not a reason to pay more.
  - Must know: Compare cost per completed task (cost per attempt divided by success rate), not per-token price.
- [ ] **Cost Diagnosis and Optimization**
  <br>Reading usage or cost data to find the dominant cost driver, picking the optimisation that addresses it — prompt caching (single, layered and rolling breakpoints and where to place them), batch processing or token budgets — and estimating the saving.
  - 📖 Lesson: [CCDV-F Cost Diagnosis and Optimization: Prompt Caching, Batches and Token Budgets](https://www.savemycert.com/revision/claude-certified-developer-foundations/ccdv-f-cost-optimization-prompt-caching-batches-budgets/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: Price every usage field before optimising: output is often the dominant cost even when cache reads are the largest token count.
  - Must know: Total input = input_tokens + cache_creation_input_tokens + cache_read_input_tokens; a report that ignores the cache fields understates the bill.

### Domain 6: Prompt and Context Engineering

**Weight: 15%.** Managing context in long-running sessions, revising prompts against regression evaluations, structured output with defensive parsing, and grounding answers in supplied documents with citations.

- [ ] **Context Management for Long-Running Sessions**
  <br>Spotting context bloat or drift in a long-running session or agent and choosing the technique that restores the intended behaviour: compaction, pruning tool output, subagent isolation, or clear criteria for starting a fresh session.
  - 📖 Lesson: [CCDV-F Context Management for Long-Running Sessions: Context Rot, Clearing, Compaction, Subagents and Fresh Sessions](https://www.savemycert.com/revision/claude-certified-developer-foundations/ccdv-f-context-management-long-running-sessions/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: Quality falls as context grows, well before the window limit; the fix is less context, not a bigger window, a cache or a later trigger.
  - Must know: Look before you trim: /context shows what is in the window now, /usage shows where usage went, and applied_edits shows what context editing cleared.
- [ ] **Prompt Revision**
  <br>Revising a prompt to close a gap regression evaluations exposed between intended and actual output — clearer instructions, system versus user placement, zero-, one- or few-shot examples, output constraints and input sanitisation — and keeping the gap closed.
  - 📖 Lesson: [CCDV-F Prompt Revision: Instruction Clarity, Placement, Few-Shot Examples, Constraints and Sanitisation](https://www.savemycert.com/revision/claude-certified-developer-foundations/ccdv-f-claude-prompt-revision-examples-and-placement/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: Most regressions are requirements the prompt never stated: name the audience, required elements, length and the order of steps.
  - Must know: Current Claude models follow instructions literally; behaviour an older model added unprompted must now be asked for.
- [ ] **Structured Output and Defensive Parsing**
  <br>Structured outputs with strict schema validation, response validation and defensive parsing of free-text fallbacks, so malformed or unexpected model output cannot break the code downstream.
  - 📖 Lesson: [CCDV-F Structured Output and Defensive Parsing: JSON Outputs, Strict Tools, Schema Validation and Free-Text Fallbacks](https://www.savemycert.com/revision/claude-certified-developer-foundations/claude-structured-outputs-json-schema-defensive-parsing/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: On the Claude API every stop reason returns HTTP 200: parse JSON only at end_turn and strict tool input only at tool_use, and route every other stop separately (Bedrock reports a schema failure as a 400).
  - Must know: schema_enforcement_failed is billed with unusable content and the SDK does not retry it: discard it, keep it out of history, resend from your code (server tools may run again), then fix the prompt or schema and route repeat failures to a person.
- [ ] **Grounding and Source Citation**
  <br>Building a request that grounds answers in the supplied documents, cites their source and answers “not found” when the documents do not contain the answer, and deciding from corpus size, cost and freshness whether to put the whole document set in context or retrieve only the relevant passages.
  - 📖 Lesson: [CCDV-F Grounding and Source Citation: Not-Found Replies, Citations, Search Results and RAG vs Full Context](https://www.savemycert.com/revision/claude-certified-developer-foundations/claude-grounding-citations-rag-vs-full-context/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: Grounding needs two clauses: answer only from the supplied documents, and reply with one exact string when they do not contain the answer. “Use as a reference” is not grounding.
  - Must know: When code acts on “not found”, make it a fixed sentinel sent alone, never translated or reworded, and check for it before demanding citations from a reply.

### Domain 7: Security and Safety

**Weight: 8%.** Prompt-injection and jailbreak exposure of agents that read untrusted content, deterministic guardrails and least privilege, and handling Anthropic API keys and credentials safely.

- [ ] **Prompt Injection and Jailbreak Defense**
  <br>Assessing how exposed an agent that processes untrusted content is to prompt injection and jailbreaks, and choosing layered mitigations that stop data leakage and unintended actions without breaking what the agent is for.
  - 📖 Lesson: [CCDV-F Prompt Injection and Jailbreak Defense: Threat Models, Exposure, Tool-Result Hygiene, Screens and Layered Mitigations](https://www.savemycert.com/revision/claude-certified-developer-foundations/ccdv-f-prompt-injection-jailbreak-defense/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: Two threat models: in jailbreaks and direct injection the user is the adversary; in indirect injection the user is trusted and the attack hides in content Claude reads.
  - Must know: An injection leaks data when an agent has untrusted input, private data and a way out together; removing the leg its job does not need is the most reliable fix.
- [ ] **Deterministic Guardrails and Least Privilege**
  <br>Layering guardrails, granting least privilege and using hooks as deterministic enforcement, so destructive actions cannot run even when the model is given adversarial instructions.
  - 📖 Lesson: [CCDV-F Deterministic Guardrails and Least Privilege: Hooks, Permission Rules, Sandboxing and Scoped Credentials](https://www.savemycert.com/revision/claude-certified-developer-foundations/ccdv-f-deterministic-guardrails-least-privilege-hooks/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: Prompt rules, tool descriptions, LLM judges and bigger models reduce how often a destructive action is attempted; only controls outside the model guarantee it cannot run.
  - Must know: The strongest guardrail removes the capability: a read-only role, a fine-grained token, a task-scoped cloud role, or an API that rejects out-of-policy values.
- [ ] **API Key and Credential Handling**
  <br>Handling Anthropic API keys and credentials in development and production: proxying through a server instead of embedding keys in clients, workspace-scoped keys versus admin keys, separate environments, rotation and access monitoring, so no key is exposed beyond its intended scope.
  - 📖 Lesson: [CCDV-F API Key and Credential Handling: Proxies, Key Types, Workspaces, Rotation and Monitoring](https://www.savemycert.com/revision/claude-certified-developer-foundations/ccdv-f-claude-api-key-credential-handling/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: Never ship a Claude API key to a browser or app: call your own back end, which builds a fresh request; dangerouslyAllowBrowser only opts in to exposure.
  - Must know: A request carrying an Origin header is a browser request; HIPAA-ready and Legacy ZDR organizations refuse those with a 401 even with the dangerous-direct-browser header.

### Domain 8: Tools and MCP

**Weight: 10%.** Designing tools and shaping their responses, building and integrating MCP servers (resources, tools, prompts, transports, authentication), and choosing between built-in tools, custom tools, Skills and MCP.

- [ ] **Tool Design and Response Shaping**
  <br>Implementing a tool for an integration need: its function schema, a description that drives correct calls, a response shaped so the model gets a minimal, actionable result, error handling, which side executes it, an approval pattern, and assembling the tool set for performance.
  - 📖 Lesson: [CCDV-F Tool Design and Response Shaping: Descriptions, Schemas, Results, Errors, Approval and Tool Search](https://www.savemycert.com/revision/claude-certified-developer-foundations/ccdv-f-claude-tool-design-descriptions-response-shaping/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: The description is the main lever on tool use: say what the tool does, when to use it and when not, what it returns and its caveats; it travels with the tool, unlike a system prompt rule.
  - Must know: Name parameters for what the backend needs (account_id, not user), describe formats, use enums for closed sets and add input_examples for format-sensitive inputs.
- [ ] **MCP Server Development and Integration**
  <br>Building, deploying and integrating an MCP server into Claude applications and workflows — its resources, tools and prompts, the choice of transport (stdio or HTTP) and authentication.
  - 📖 Lesson: [CCDV-F MCP Server Development and Integration: Primitives, Tool Results, Transports, Authorization and Claude Integrations](https://www.savemycert.com/revision/claude-certified-developer-foundations/ccdv-f-mcp-server-development-transports-auth/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: Tools are model-controlled, resources application-controlled and prompts user-controlled; the Messages API MCP connector supports only tools, while Claude Code uses all three.
  - Must know: Report validation, upstream and business-logic failures as tool results with isError: true and an actionable message; protocol errors are for unknown tools and malformed requests.
- [ ] **Capability Mechanism Selection**
  <br>Comparing built-in tools, custom tools, Skills and MCP servers for a use case — where the capability must live, who maintains it, and how Claude discovers and calls it — and justifying the choice.
  - 📖 Lesson: [CCDV-F Capability Mechanism Selection: Built-in Tools vs Custom Tools vs Skills vs MCP](https://www.savemycert.com/revision/claude-certified-developer-foundations/claude-skills-vs-mcp-vs-tools-capability-selection/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
  - Must know: Three questions decide the mechanism: where the capability must run, who maintains it and how Claude discovers and calls it; the scenario's constraint picks among options that all work.
  - Must know: Server tools (web search, web fetch, code execution, tool search) run on Anthropic's infrastructure with no code to host, but they cannot reach private hosts.

## How to study for CCDV-F

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. They are all in the [CCDV-F revision notes](https://www.savemycert.com/revision/claude-certified-developer-foundations/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide), free with an account.
2. **Practice straight after reading.** Answer [CCDV-F practice questions](https://www.savemycert.com/practice/claude-certified-developer-foundations/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [CCDV-F mock exam](https://www.savemycert.com/mocks/claude-certified-developer-foundations/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)** under the real time limit (full-length mocks need Pro). Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [CCDV-F cheat sheet](https://www.savemycert.com/cheat-sheet/claude-certified-developer-foundations/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked CCDV-F questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [Claude Certified Developer – Foundations (CCDV-F) exam guide, v1.1](https://cc.sj-cdn.net/instructor/6nizmqk8tpzpfjvt6qmmav7rh/public/1794946771/Claude_Certified_Developer_-_Foundations_Exam_Guide_Updated_Dec_7.pdf): the official source (Anthropic)
- [CCDV-F certification overview](https://www.savemycert.com/certifications/claude-certified-developer-foundations/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide)
- [CCDV-F revision notes](https://www.savemycert.com/revision/claude-certified-developer-foundations/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide): every lesson, free with an account
- [CCDV-F practice questions](https://www.savemycert.com/practice/claude-certified-developer-foundations/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide): with an explanation on every option
- [CCDV-F mock exams](https://www.savemycert.com/mocks/claude-certified-developer-foundations/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide): timed; one 10-question mock is free, full-length mocks need Pro
- [CCDV-F cheat sheet](https://www.savemycert.com/cheat-sheet/claude-certified-developer-foundations/?utm_source=github&utm_medium=readme&utm_campaign=ccdv-f-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by Anthropic. Claude Certified Developer – Foundations and CCDV-F are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
