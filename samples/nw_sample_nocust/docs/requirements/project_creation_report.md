# Project Creation Report

- **Project name:** nw_sample_nocust
- **Database:** `nw`
- **Created:** January 01, 2027 17:32:25, by `genai-logic create`

## Build

The steps of *Create a system*, as in Docs "Building from Requirements". The path this build took is highlighted;
a step it did not run is greyed.

```mermaid
flowchart TD
  Req([Your requirements]) --> Start{Where you start}
  Start -->|An idea, no database| Starter[Create the project<br>from a starter database]
  Start -->|An existing database| FromDB[Create the project<br>from your database]
  Starter --> Ask
  FromDB --> Ask
  Ask[Ask about the decisions<br>that shape it] --> Model{Data model}
  Model -->|No database| Design[Design every table]
  Model -->|Your database| Add[Add only what the<br>requirements need]
  Design --> Derived
  Add --> Derived
  Derived[Add the derived columns<br>the rules fill] --> Rules
  Rules[Write the rules,<br>one file per requirement] --> Seed[Load sample data,<br>if no database]
  Seed --> Check[Smoke-test the rules]
  Check --> Guesses[List the guesses]
  Guesses --> Summary[Write the summary<br>and walkthrough]
  Summary --> Tests[Tests and traceability]
  classDef taken fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
  classDef skipped fill:#eeeeee,stroke:#9e9e9e,color:#9e9e9e,stroke-dasharray:4
  %% BUILD PATH: the AI build adds the steps it ran to "taken", and the ones it did not run to "skipped"
  class Req,Start,FromDB taken
```

### Where you start
An existing database: `nw`.

### Ask about the decisions that shape it
*(not run yet: `genai-logic create` made the project; an AI build fills this in)*

### Data model
*(not run yet: `genai-logic create` made the project; an AI build fills this in)*

### Add the derived columns
*(not run yet: `genai-logic create` made the project; an AI build fills this in)*

### Write the rules
*(not run yet: `genai-logic create` made the project; an AI build fills this in)*

### Load sample data
*(not run yet: `genai-logic create` made the project; an AI build fills this in)*

### Smoke-test the rules
*(not run yet: `genai-logic create` made the project; an AI build fills this in)*

### List the guesses
*(not run yet: `genai-logic create` made the project; an AI build fills this in)*

### Write the summary and walkthrough
*(not run yet: `genai-logic create` made the project; an AI build fills this in)*

### Tests and traceability
*(not run yet: `genai-logic create` made the project; an AI build fills this in)*

## Changes

*(each "implement reqs" on an existing project adds a dated section here, in the steps of *Change a system*:
Find the rules the requirement already has, Ask about the decisions that shape it, Data model, Add the derived
columns, Write the rules
(change only what changed), Smoke-test the rules, List the guesses)*

## Use Cases

*(each `impl req` run appends a link here to its `docs/requirements/<use_case>/ad-libs.md`)*

## Scaffold

Every project starts from a scaffold - the template `create` clones and customizes.
This project's scaffold:

- **Base template:** `/Users/val/dev/genai-logic/ApiLogicServer-dev/build_and_test/genai-logic/venv/lib/python3.13/site-packages/api_logic_server_cli/prototypes/base` (always the foundation - every project starts here)
- **Overlay:** none - this project is the unmodified base template

The scaffold provides, out of the box: SQLAlchemy ORM models, the Admin App, JSON:API endpoints with MCP support and
Swagger docs, the LogicBank rules engine, and wiring for security, Kafka messaging and AI rules. See the project's
readme (`readme.md`, or `readme_standard.md` for demo-named projects) for what was generated.

The scaffold is extensible: `--from_git=<git-url-or-directory>` overlays your own files on top of base at creation
time - see [github.com/ApiLogicServer/scaffold-sample](https://github.com/ApiLogicServer/scaffold-sample).

See `project_creation_prompt.md` in this folder for what was requested (inferred from the create command, unless a
real requirements prompt was supplied). To add business logic, say **"implement requirements"** to an AI assistant.
