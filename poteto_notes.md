# Notes on Poteto's Agent Workflow

## Inverse Pyramid on how to trust your agents more

Order in which you spend time on your agent's environment (Descending):

### 1. (Deterministic) Codebase

- good api design
- architecture
- refactoring

### 2. (Deterministic) Static Analysis

- lints
- types
- compilers
- tests
- ci

Essentially, these two first slices are saying to keep your codebase clean. Good inputs == good outputs.

> "These two layers constrain what the agents can do and force them to do the right thing by default."

### 3. Verification

Find bugs and check properties and invariants that you want to hold true.

- formal
- runtime

Here, you want agents to know your intent.

### 4. Prose

- Rules
- Skills
- AGENTS.md

This slice gives your agents good judgement.

### 5. Human Review

---

## Codebase

- Code is the biggest input, so bad code gets copied by agents (analogous to weeds in a garden)
- Pristine codebase

### Dune: A framework for agents

- One folder per feature
- Strict import bans
- No comments in code (99% of comments anyways, it makes agents untrustworthy down the line)
- Nuance tends to lead to slop (use effect in react?)
- Directory Structure is a form of context
- Stope agents from writing unsolicited markdown
- Quick fixes considered harmful
- Use lint rules that give good and helpful error messages that say to fix the root cause instead of patching around it
  - over time it turns into a list of deterministic checks
  - turns in to less things in code review

### Verificaation is the most important step

- Look at verification artifacts instead (videos, screenshots, diagrams, formal verification)
- **Runtime verification** (give the agent a way to run for itself and give it debugging tools that humans would use)
- **A feature map**, a site map of all of the features available in the application from the users point of view (shared vocabulary for your agent)
- **Custom CLIs**: cuts down on token usage, give agents repeatable avenues to run code, testable, (commands invoking the app with `--flags` etc)
- **Formal verification** (very important but not silver bullet, more of a tool and layer in agent environment)
  - **TLA+**: Model a state machine. Check that its rules hold
  - **Lean**: Write proofs about code. Check every logical step (for bugs)
  - formal verification helps you reason about how your product should work (poteto's `/statechart` skill: [github.com/cursor/plugins/tree/main/pstack](https://github.com/cursor/plugins/tree/main/pstack))
    - helps you visualize state machines from the user's POV
- **bombadil** (property testing for UI on GitHub)

### Don't automate a bad loop

1. agent writes good code → agent verifies it → issues found
2. another agent verifies the previous agent's good code etc...
