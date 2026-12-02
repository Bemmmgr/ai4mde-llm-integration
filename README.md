# LLM integration for AI4MDE Studio

Master's thesis project: **Design Patterns for LLM Integration in Application Frameworks** (Leiden University, LIACS, 2026).

This repository is my fork of [ai4mde/studio](https://github.com/ai4mde/studio), an open-source environment in which users draw UML class, activity and use case diagrams and generate working Django prototypes from them. For the thesis I extended Studio so that LLM features can be declared on the domain model and are generated, with their runtime support, into the prototype application.

> **Versions.** The submitted state is the tag [`thesis-final`](https://github.com/Bemmmgr/ai4mde-llm-integration/tree/thesis-final) (`4a8dd6a9`, 3 November 2026), identical to the branch `feature/XiangyuLi-2026-Thesis-AIIntegration` in the upstream repository. Commits after that tag are follow-up work in this fork only.

## The thesis in brief

Developers adding LLM features must decide how application data reaches the model, when calls are made, and how responses change application state. The thesis answers this with three connected artefacts:

- **A pattern catalogue** of eight LLM integration patterns drawn from literature and framework documentation. Each entry gives the problem, solution structure, applicability conditions and trade-offs.
- **A reference architecture** showing how the patterns cooperate within a feature, and which responsibilities belong to shared framework support versus application logic.
- **An implementation in AI4MDE Studio** of seven of the patterns, combined in two features of a generated library management application.

The scope is application-controlled features (single calls and fixed chains), not agents. The checks demonstrate specified behaviour with controlled model responses; they do not evaluate the quality of generated content.

## How it works

```mermaid
flowchart LR
  subgraph Studio["AI4MDE Studio"]
    Editor["Diagram editor<br/>ai_config on an attribute"] --> Validator["Shared config validator"]
    Validator --> Generator["Prototype generator"]
  end
  Generator -->|"bindings + ai_runtime package"| Trigger
  subgraph App["Generated Django application"]
    Trigger["post_save receiver<br/>or member action"] --> Runtime["ai_runtime<br/>context, prompt, provider, parsing, chain"]
    Runtime --> Outcome["RunOutcome<br/>status, proposed value, write flag"]
    Outcome --> Write["Binding updates the field"]
  end
  Runtime <-->|"request / response"| LLM["OpenAI / Groq"]
```

An attribute in the domain model carries an `ai_config`: its trigger, context settings, prompt template, service profile and output constraints. The generator validates it, produces the event or action binding, and copies an `ai_runtime` package into the prototype, so the generated application runs its LLM features without depending on the Studio backend. Every run returns a `RunOutcome`; only the binding writes to the database.

The library example uses two features:

- **Late-return risk assessment.** Creating a book loan triggers an assessment (LOW, MEDIUM or HIGH with a reason) from the member's earlier, completed borrowings.
- **Reading-plan generation.** A member asks for a plan; a fixed three-step chain infers preferences, recommends three titles, then orders them and writes a summary.

## Patterns and where they live

| Pattern | Implementation |
|---|---|
| Template-based prompt construction | Jinja2 template registry and renderer: [`api/model/llm/templates`](api/model/llm/templates), runtime renderer |
| Context retrieval from application data | Domain-relationship context in Studio ([`api/model/llm/retrieval`](api/model/llm/retrieval)); time-bounded borrowing history in the runtime ([`ai_runtime_context.py.jinja2`](prototypes/backend/generation/templates/ai_runtime_context.py.jinja2)) |
| Structured output handling | Staged JSON extraction, decoding and Pydantic validation: [`api/model/llm/parsers`](api/model/llm/parsers) |
| Prompt chaining | Fixed-step chains: [`api/model/llm/chains`](api/model/llm/chains), [`ai_runtime_reading_plan.py.jinja2`](prototypes/backend/generation/templates/ai_runtime_reading_plan.py.jinja2) |
| Declarative LLM configuration | Attribute-level `ai_config`, its editor ([`AiConfigSection.tsx`](frontend/src/lib/features/diagram/components/modals/EditNodeModal/components/EditAttributes/AiConfigSection.tsx)) and a validator shared by generation and runtime |
| LLM service abstraction and selection | Routing by service profile, timeouts, no automatic retries: [`ai_runtime_routing.py.jinja2`](prototypes/backend/generation/templates/ai_runtime_routing.py.jinja2) |
| Invocation binding | Generated `post_save` receiver and user action that hand the record and its configuration to the runtime |
| Semantic caching | Design only, analysed in the thesis; not implemented |

## Engineering decisions

- **No information from the future.** Risk context uses only borrowings returned before the current loan date and excludes the current loan. Overdue days and per-category summaries are computed in code; the model only judges the level.
- **Budgets instead of silent truncation.** Too much history or an over-long prompt skips the assessment and records why, rather than cutting the context.
- **Untrusted output fails in stages.** JSON extraction, decoding and schema validation report separately. The reading plan's last step must be a permutation of the recommended titles. Any failed step stops the chain and keeps the stored value.
- **AI failures and database writes are kept apart.** The runtime proposes a value; the binding writes it with `QuerySet.update()`, so a model error never hides a database error and no second save signal fires.
- **Unsupported configuration is rejected at generation time**, so the generator never produces an application that cannot run.
- **Reproducible checks.** Fake mode covers every business path without provider calls. A real-provider smoke requires a passing fake run on the same source fingerprint first. Invocation records separate logical calls, provider attempts and HTTP requests.

## My contribution

AI4MDE Studio is an existing research platform with contributions from many people since 2023. Its modelling interface, metamodel, project management, prototype generation pipeline and basic OpenAI and Groq calls were already in place.

My work is the LLM integration layer described above, across three parts of the codebase: the Django API (`api/model/llm`), the prototype generator and its runtime templates (`prototypes/backend/generation`), and the React attribute editor. It also includes the library example ([`examples/library/bl1.2`](examples/library/bl1.2/README.md)) and the validation tooling ([`docs/evidence`](docs/evidence/readme.md)). In numbers: 71 commits, 107 files, +7,548 / −356 lines between the upstream base and `thesis-final`.

## Validation

| Check | Result |
|---|---|
| Business gates on a freshly generated library prototype, fake mode | 38 passed |
| Attribute AI-configuration editor (Vitest, Testing Library) | 13 passed |
| Validation tooling unit tests | 7 passed |
| Real-provider smoke (Groq and OpenAI, five calls) | Passed on 23 October 2026 |

Commands are in the [validation notes](docs/evidence/readme.md).

## Running it

Requires Docker with Compose and Git (WSL on Windows). See [setup](docs/guides/source/setup.md) for details.

```bash
git clone https://github.com/Bemmmgr/ai4mde-llm-integration.git
cd ai4mde-llm-integration

# Local credentials file (Git-ignored); fill in OPENAI_API_KEY and GROQ_API_KEY,
# or set AI_RUNTIME_FAKE=1 in config/prototypes.env to run without provider calls
[ -f config/secrets.env ] || cp config/secrets.env.example config/secrets.env

docker compose up -d --build
```

Open [http://ai4mde.localhost](http://ai4mde.localhost); the login is in `config/api.env`. Upload `project.json` from [`examples/library/bl1.2`](examples/library/bl1.2/README.md) under Projects, then select **Generate Prototype** and **Run**.

### AI credentials and modes

- `config/secrets.env` is never committed; each operator uses their own provider keys and account.
- Real mode (`AI_RUNTIME_FAKE=0`) is the default. Missing or invalid keys make the AI actions fail; they do not fall back to fake mode. Fake mode returns fixed demonstration responses and does not run model inference.
- After changing the mode, run `docker compose up -d studio-prototypes` and select **Run** again.
- `docker compose down` keeps the PostgreSQL volume. Avoid `down -v`, which deletes it.

More: [user guide](docs/guides/source/users-guide.md) · [architecture](docs/guides/source/architecture.md).

## Limitations

- Fixed chains only: no agents and no tool-calling loops. Retrieval follows model relationships and ORM queries; it is not vector search.
- The configuration validator supports the two library features, not arbitrary feature definitions.
- LLM calls run synchronously inside the request, and the risk assessment runs within the save transaction; there is no task queue or idempotency handling.
- The checks verify structure and contracts, not whether a risk judgement or recommendation is good.

## Licence and credits

GPL-3.0, as the upstream project; see [LICENSE](LICENSE). AI4MDE Studio is developed by the AI4MDE initiative at [LIACS](https://liacs.leidenuniv.nl/), Leiden University; see the [upstream repository](https://github.com/ai4mde/studio) for the platform and its contributors.
