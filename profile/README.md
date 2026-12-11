![Thinking](thinker_rodin_sculpture.jpg)

# Code is Easy, State is Hard.
Building new applications has never been difficult. The real challenge has always been in performance, continuity and state management. Getting to production is just the beginning of the journey, and the real work lies in keeping the system stable while it grows, and proving it works as intended.

## AI Tooling
LLMs are a force multiplier, not a replacement. My personal workflow relies on local LLM tooling ([Pi Harness](https://pi.dev/), Qwen [3.6](https://huggingface.co/collections/Qwen/qwen36)/[3.8](https://huggingface.co/collections/Qwen/qwen38)) to handle scaffolding, transformations and boilerplate. All core logic, architecture, state decisions are my own.

* Development: AI-assisted analysis, boilerplate and refactoring.
* Documentation: AI-generated readmes and auto-docs with manual review / edits.
* Articles: Blog posts and articles are my own words; AI is used for summaries and review.
* Communication: All human.

## Projects
### [Agent Sandbox](https://github.com/pragmatic-systems/Pragmatic.AgentSandbox)
A hardened, locked-down Docker environment for Pi and Github Agent harnesses. Designed to provide a secure, reproducible developer tool chain with baked in agent hosting.

### [CakeCI](https://github.com/pragmatic-systems/Pragmatic.CakeCI)
Platform agnostic CI / CD tool chain built in .Net Cake that can be run locally, or through GitHub, Jenkins, CircleCI. Dog-foods itself to verify, test and publish its own packages.

### [CQRS](https://github.com/pragmatic-systems/Pragmatic.CQRS)
Sub-set of MediatR functionality re-implemented from the interfaces using a local model. Experimenting with local bot tooling on recursive, generic problems and optimisation. This achieves functional and performance parity with the original, and comes without a license restriction.

### [TemplateApi](https://github.com/pragmatic-systems/Pragmatic.TemplateApi)
Production ready .Net Api + Postgres template, comes with a Hangfire job server and full OIDC / RBAC support, covered by a comprehensive test harness running on Test Containers. Currently backend-focused, with frontend integration planned.
