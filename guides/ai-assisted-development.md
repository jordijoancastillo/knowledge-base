# AI-Assisted Development Workflow

## 1. Philosophy

AI coding agents are development collaborators, not autonomous decision-makers.

The human developer remains responsible for:

- Project objectives
- Architecture
- Technical decisions
- Mathematical correctness
- Financial assumptions
- Security
- Validation
- Production deployment

Delegate implementation, exploration and repetitive tasks while retaining ownership of the system.

Optimize for correctness, maintainability and reproducibility rather than code generation speed alone.

## 2. Development ecosystem

| Tool | Responsibility |
|---|---|
| VS Code | Primary development environment |
| Codex | AI-assisted analysis, implementation and review |
| Claude Code | AI-assisted analysis, implementation and review |
| Git | Version control and change isolation |
| GitHub | Collaboration and repository management |
| uv | Python environment management |
| npm | JavaScript dependency management |
| Ruff / Oxlint | Code quality |
| pytest / Vitest | Automated validation |
| Jupyter | Research and exploration |

Codex and Claude Code can perform overlapping roles.

Assign responsibilities according to task complexity, available context and observed performance rather than assuming one agent is always superior.

## 3. Human and AI responsibilities

| Activity | Human | AI Agent |
|---|---|---|
| Define objectives | Own | Assist |
| Design architecture | Approve | Propose |
| Select financial assumptions | Own | Challenge |
| Write implementation | Review | Execute |
| Generate tests | Review | Execute |
| Validate mathematical correctness | Own | Assist |
| Review code | Approve | Assist |
| Modify dependencies | Approve significant changes | Propose |
| Deploy production systems | Authorize | Assist |
| Execute live trades | Authorize and control | Restricted |

## 4. Standard development lifecycle

Follow this sequence:

1. Define the objective.
2. Provide context.
3. Inspect the existing repository.
4. Identify constraints.
5. Produce an implementation plan.
6. Review the plan.
7. Implement incremental changes.
8. Generate and execute tests.
9. Review the Git diff.
10. Request independent review when appropriate.
11. Resolve findings.
12. Commit verified changes.
13. Update documentation.

For small changes, several steps can be combined.

For high-risk financial or infrastructure changes, preserve explicit review stages.

## 5. Prompt engineering for coding agents

A useful development prompt contains:

- Objective
- Context
- Existing architecture
- Requirements
- Constraints
- Expected deliverables
- Acceptance criteria
- Validation procedure

### Reusable prompt template

    Objective:
    Describe the problem to solve.

    Context:
    Explain the existing project and relevant files.

    Requirements:
    Define the required functionality.

    Constraints:
    Specify technologies, compatibility and restrictions.

    Acceptance criteria:
    Describe how success will be measured.

    Instructions:
    Inspect the existing implementation first.
    Identify relevant assumptions and dependencies.
    Propose a plan before complex modifications.
    Avoid unrelated changes.
    Implement the solution.
    Run relevant tests.
    Report modified files and remaining limitations.

Avoid ambiguous instructions such as "improve everything" or "make the code better."

## 6. Repository-level context

Maintain durable project information inside the repository.

| File | Purpose |
|---|---|
| README.md | Project overview |
| AGENTS.md | Instructions for compatible coding agents |
| CLAUDE.md | Claude Code project instructions |
| docs/architecture.md | System architecture |
| docs/decisions/ | Architectural decision records |
| docs/data-sources.md | Data provenance |
| docs/methodology.md | Research methodology |
| docs/roadmap.md | Development priorities |
| docs/runbook.md | Operational procedures |

Only create documentation that provides practical value.

Avoid maintaining multiple contradictory versions of the same information.

## 7. Recommended AGENTS.md template

    # Project Instructions

    ## Objective

    Describe the purpose of the project.

    ## Technology Stack

    Python managed with uv.
    Use project-specific dependencies.

    ## Architecture

    Describe the main modules and their responsibilities.

    ## Development Rules

    Inspect existing code before making changes.
    Prefer small, testable functions.
    Avoid unnecessary dependencies.
    Preserve backward compatibility where required.
    Do not modify unrelated files.

    ## Testing

    Run relevant automated tests.
    Add tests for important new functionality.
    Do not weaken tests to hide implementation errors.

    ## Security

    Never expose credentials.
    Never commit secrets.
    Treat external input as untrusted.

    ## Financial Restrictions

    Do not execute live orders.
    Do not modify production configuration.
    Do not deploy without explicit approval.
    Validate financial calculations independently.

    ## Deliverables

    Summarize changes.
    List modified files.
    Report tests executed.
    Identify limitations and unresolved issues.

Adapt these instructions to each project's actual requirements.

## 8. Working with Claude Code

Maintain project-specific instructions in CLAUDE.md.

Where practical, reference shared project documentation rather than duplicating it.

Example:

    # Claude Code Instructions

    Follow the project conventions described in AGENTS.md.

    Review README.md and relevant architecture documentation.

    Use uv for Python dependency management.

    Run relevant tests before completing implementation.

    Respect all security and deployment restrictions.

A file referencing another document is not a substitute for verifying that the agent has actually read the required context.

## 9. Multi-agent development

Use two agents when independent analysis or validation provides meaningful value.

### Model A — Single agent

Best suited for:

- Small features
- Simple bug fixes
- Documentation
- Routine refactoring
- Straightforward tests

One agent implements and validates the change.

### Model B — Implementer and reviewer

Agent 1:

- Understand requirements.
- Implement functionality.
- Write tests.
- Report changes.

Agent 2:

- Independently inspect implementation.
- Identify bugs and architectural risks.
- Challenge assumptions.
- Review test coverage.
- Propose corrections.

The human decides which findings to address.

### Model C — Independent competing approaches

Provide the same problem to both agents independently.

Ask each to produce:

- Proposed architecture
- Algorithm or implementation
- Assumptions
- Advantages and disadvantages
- Complexity analysis
- Validation methodology

Compare both solutions before selecting an approach.

Useful for:

- Quantitative algorithms
- Data pipelines
- Architectural decisions
- Performance optimization
- Complex financial calculations

Agreement between agents does not establish correctness.

### Model D — Specialized parallel development

Assign independent components to different agents.

Examples:

- Agent 1: Python backend.
- Agent 2: React frontend.
- Agent 3: Test suite or independent validation.

Define interfaces and contracts before parallel implementation.

Use separate branches or Git worktrees to avoid conflicting edits.

## 10. Git worktrees for parallel agents

Git worktrees allow multiple working directories to share the same repository history.

Example from the main repository:

    git status

    git worktree add ../project-codex -b feature/codex-experiment

    git worktree add ../project-claude -b feature/claude-experiment

Each agent can work in a separate directory and branch.

Inspect worktrees:

    git worktree list

Compare changes:

    git diff main...feature/codex-experiment

    git diff main...feature/claude-experiment

Remove a worktree when it is no longer needed:

    git worktree remove ../project-codex

Review and preserve useful changes before removing worktrees or branches.

Each Python worktree should have its own environment synchronized through uv.

Each JavaScript worktree should restore its own dependencies through npm.

Never allow concurrent agents to modify the same files without coordination.

## 11. Context management

Avoid giving agents unnecessary information.

Provide:

- Relevant source files.
- Clear project boundaries.
- Current task description.
- Applicable architecture documentation.
- Relevant test cases.
- Known constraints.

Avoid:

- Entire unrelated repositories.
- Large raw datasets.
- Secret configuration files.
- Irrelevant conversation history.
- Repeating outdated instructions.

For long-running projects, maintain a concise project status document containing:

- Current objective
- Completed work
- Important decisions
- Open issues
- Next steps
- Relevant commands

Repository documentation should remain the durable source of truth.

## 12. Task decomposition

Break complex requirements into independently testable tasks.

Example: building an overnight trading strategy.

1. Define the trading hypothesis.
2. Validate historical market data.
3. Implement trading calendar handling.
4. Calculate overnight returns.
5. Define entry and exit conditions.
6. Model transaction costs.
7. Implement portfolio construction.
8. Implement backtesting.
9. Calculate performance metrics.
10. Perform out-of-sample validation.
11. Generate research report.
12. Prepare paper trading integration.

Avoid requesting a complete trading system in a single implementation step.

Each component should have explicit inputs, outputs and validation criteria.

## 13. Quantitative research with AI

AI agents can accelerate:

- Literature exploration
- Mathematical derivations
- Algorithm implementation
- Data preparation
- Feature engineering
- Backtesting
- Visualization
- Test generation

However, independently verify:

- Mathematical formulas
- Matrix dimensions
- Return definitions
- Time alignment
- Price adjustment methodology
- Trading calendar assumptions
- Transaction costs
- Statistical significance
- Risk calculations

Pay particular attention to:

- Look-ahead bias
- Survivorship bias
- Data leakage
- Overfitting
- Multiple hypothesis testing
- Corporate actions
- Incorrect annualization
- Unrealistic execution assumptions

The agent should explain the methodology, not merely produce attractive results.

## 14. Independent numerical validation

For critical financial calculations, implement small reference examples that can be verified manually.

Example:

    Starting capital: 100,000 EUR

    Period 1 return: +10%
    Period 2 return: -10%

    Expected final capital: 99,000 EUR

    Expected cumulative return: -1%

Use deterministic test cases before running large backtests.

For more complex calculations, compare independent implementations where appropriate.

Examples:

- NumPy versus a direct mathematical implementation.
- Pandas versus Polars.
- DuckDB SQL versus Python calculations.
- Vectorized backtest versus event-driven reference implementation.

Use tolerances appropriate to the calculation and numerical precision.

## 15. Testing strategy

| Test type | Purpose |
|---|---|
| Unit tests | Validate individual functions |
| Integration tests | Validate interactions between components |
| Regression tests | Prevent reintroducing previous bugs |
| Property-based tests | Validate general invariants |
| Reference tests | Compare with known mathematical results |
| End-to-end tests | Validate complete workflows |
| Performance tests | Measure speed and resource consumption |

Python commands:

    uv run pytest

    uv run ruff check .

Frontend commands, where configured:

    npm run lint

    npm run build

    npm test

Passing tests are necessary but not sufficient evidence of correctness.

Review whether the tests actually validate the required behavior.

## 16. Code review prompt

    Act as an independent senior software engineer
    and quantitative researcher.

    Review the current Git diff against the base branch.

    Identify:
    - Logic errors
    - Mathematical inconsistencies
    - Data leakage
    - Security vulnerabilities
    - Breaking changes
    - Performance problems
    - Missing edge cases
    - Inadequate tests
    - Unnecessary complexity

    Prioritize findings by severity.

    For each finding, provide:
    - File and relevant code location
    - Description of the issue
    - Evidence
    - Potential consequences
    - Proposed correction

    Do not modify the implementation during
    the initial review.

    Distinguish confirmed defects from
    speculative improvements.

## 17. Architecture review prompt

    Review the current system architecture.

    Evaluate:
    - Separation of responsibilities
    - Dependency management
    - Data flow
    - Interface contracts
    - Scalability
    - Maintainability
    - Security
    - Testability
    - Operational complexity
    - Deployment requirements

    Identify unnecessary complexity.

    Propose incremental improvements rather
    than a complete rewrite unless justified.

    Explain the trade-offs of each recommendation.

## 18. Debugging prompt

    Investigate the following error.

    First reproduce the problem if possible.

    Inspect relevant files, configuration,
    dependencies and execution context.

    Identify the root cause before proposing changes.

    Make the smallest appropriate correction.

    Add a regression test when practical.

    Verify that the correction resolves the issue
    without introducing unrelated changes.

    Report any remaining uncertainty.

Do not repeatedly apply speculative fixes without understanding the underlying failure.

## 19. Refactoring workflow

Before refactoring:

1. Understand existing behavior.
2. Establish baseline tests.
3. Measure performance if relevant.
4. Identify the specific problem.
5. Define the desired improvement.

During refactoring:

- Preserve external behavior.
- Make incremental changes.
- Avoid unrelated feature development.
- Run tests frequently.

After refactoring:

- Compare results with baseline.
- Review performance changes.
- Update relevant documentation.
- Inspect the final diff.

Separate behavior-changing features from structural refactoring whenever practical.

## 20. Security and permissions

Use the minimum permissions required for the task.

Require explicit review for:

- File deletion
- Bulk modifications
- Dependency installation
- Database migrations
- External network operations involving sensitive data
- Cloud infrastructure modifications
- Production deployments
- Broker connections
- Financial execution

Never provide agents with unnecessary access to:

- Private SSH keys
- API credentials
- Broker passwords
- Personal documents
- Production databases
- Unrelated repositories

A private GitHub repository does not automatically make every external AI interaction private.

Review provider settings, organizational policies and data-sharing requirements.

## 21. Trading environment separation

Maintain explicit boundaries between:

| Environment | Purpose |
|---|---|
| Research | Historical data analysis |
| Backtesting | Simulated execution |
| Paper trading | Broker-connected simulated trading |
| Production | Real financial execution |

Use separate configurations and credentials.

Production controls should not depend solely on instructions in a prompt.

Implement independent safeguards such as:

- Position limits
- Order size limits
- Trading permissions
- Exposure limits
- Kill switches
- Monitoring
- Audit logs
- Explicit execution authorization

An AI-generated strategy must never be treated as production-ready solely because its backtest is profitable.

## 22. Dependency management

Python:

    uv add PACKAGE

    uv sync --locked

JavaScript:

    npm install PACKAGE

    npm ci

Review new dependencies for:

- Actual necessity
- Maintenance status
- Compatibility
- Licensing
- Security implications
- Performance impact

Do not allow agents to introduce large frameworks when a small existing dependency is sufficient.

Commit updated lockfiles alongside dependency changes.

## 23. Documentation and architectural decisions

Record important technical decisions.

Suggested structure:

    docs/
    ├── architecture.md
    └── decisions/
        ├── 001-data-storage.md
        ├── 002-backtesting-engine.md
        └── 003-execution-architecture.md

An architectural decision record should contain:

- Title
- Status
- Context
- Decision
- Alternatives considered
- Consequences
- Date

Document why a decision was made, not just what was implemented.

This helps future developers and AI agents understand the reasoning behind the existing architecture.

## 24. Performance optimization

Do not optimize prematurely.

Recommended process:

1. Measure baseline performance.
2. Identify bottlenecks.
3. Propose targeted improvements.
4. Implement changes.
5. Compare correctness.
6. Measure again.

Potential optimization tools:

- NumPy vectorization
- Polars
- DuckDB
- Parquet
- Multiprocessing
- Numba
- Rust

Select technologies based on measured requirements, not perceived sophistication.

Preserve a correct reference implementation when optimizing complex algorithms.

## 25. Cost and resource management

AI-assisted development consumes:

- Model usage allowances
- API tokens
- Local CPU and RAM
- Context window capacity
- Human review time

Use smaller, well-defined tasks.

Avoid running multiple agents simultaneously unless independence or parallel execution provides a clear benefit.

Reuse project documentation rather than reconstructing context repeatedly.

Stop unused processes and development servers.

For applications using paid LLM APIs, monitor usage and costs separately from coding-agent subscriptions.

## 26. Definition of done

A task is complete when:

- [ ] Requirements are satisfied.
- [ ] Implementation is understandable.
- [ ] Changes remain within scope.
- [ ] Relevant tests pass.
- [ ] Important edge cases are covered.
- [ ] Mathematical assumptions are validated.
- [ ] Security requirements are respected.
- [ ] No credentials are exposed.
- [ ] Dependencies are justified.
- [ ] Documentation is updated when necessary.
- [ ] Git diff has been reviewed.
- [ ] Remaining limitations are documented.
- [ ] Changes are committed.
- [ ] Deployment has been explicitly authorized, if applicable.

## 27. Recommended daily workflow

    git status

    git pull --ff-only

Define the next task.

Ask an agent to inspect the relevant context.

Review its proposed approach.

Implement the change.

Run validation:

    uv run pytest

    uv run ruff check .

Review changes:

    git diff

Request independent review for significant modifications.

Stage verified files:

    git add FILE

    git diff --staged

    git commit -m "Describe implemented change"

    git push

Adapt commands to the project's actual tooling.

## 28. Core principles

- Human ownership of architecture and decisions.
- AI-assisted implementation.
- Independent verification of important results.
- Small, reviewable changes.
- Reproducible environments.
- Explicit financial assumptions.
- Reliable automated tests.
- Minimal necessary permissions.
- Clear separation of research and production.
- Durable knowledge stored in the repository.

The objective is not to generate the maximum amount of code.

The objective is to build reliable systems faster while retaining technical understanding and control.

## References

- https://developers.openai.com/codex/
- https://code.claude.com/docs/
- https://agents.md/
- https://git-scm.com/docs/git-worktree
- https://docs.pytest.org/
- https://docs.astral.sh/uv/
