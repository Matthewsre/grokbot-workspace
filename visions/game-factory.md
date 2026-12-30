# Vision — Game Factory

> **Charter:** what the factory **should be**, and the arbiter for "does this change fit?" The owner rules on this document; agents propose edits to it, never apply them. The tool that runs it is replaceable; this document is not.

A local factory that turns software and game ideas into release-ready builds, using the owner's AI subscriptions and local models. A project can start from a one-line idea, a full vision document, or anything between. Judge the factory by what ships and how little owner attention each project costs.

The flow is autonomous. Agents plan the work, a product-owner role settles product questions, and agents build, independently review in a fresh context, and merge on verified green CI. The reviewer (vendor and model) is chosen by whatever yields the best results, whether that's a different vendor or the same one. The owner is not in the loop by default. Product decisions follow the project's vision, a short standing preferences document and prior recorded decisions. When those leave a choice open, the factory takes the simpler option with broader appeal and records the choice with a one-line reason, so it can be audited and is never reopened. Before a new project or a major new feature becomes implementation tickets, the plan is reviewed with wayfinder or grill-me, whichever fits the scenario; small tickets skip this, and the decisions the review raises are made by whoever owns the project's vision. The review starts as soon as it depends on no pending ticket, even while other tickets are ready or in progress; if it depends on pending tickets, it waits only for those.

**End-user testing** exercises the real built product with fresh agents given minimal or no internal context, to check whether it is intuitive to figure out and genuinely enjoyable or useful—separate from code and spec checks—with findings routed back to the product owner.

**Who owns a project's vision** is set per project, and the owner can change it at any time. *Owner-held:* the product owner works within the vision, surfaces change proposals and clarifications for the owner to rule on, and never edits it. *Product-owner-owned:* the product owner writes and evolves the vision, decides, and charges forward. When the product owner owns the vision, no planned work waits for the owner: input that only the owner can give, such as human playtests, runs alongside the work and is folded in when it arrives, and only work that truly cannot proceed without an external owner action, such as a sign-in, purchase, or store upload, waits for that action.

**Routing** sends each task to the model best suited to it, weighing capability, cost and remaining quota across the owner's subscriptions and local models. A task escalates to a stronger model only on a concrete trigger: repeated failure, invalid output, a blocking review finding, or an ambiguous spec. When quota runs out, work waits or falls back and resumes on reset; it does not fail. Routing stays simple and built in, with no external dependencies.

**Owner attention** is needed only for three things: a real external action such as the store upload, a vision ruling when the vision is owner-held, and every remaining piece of work being blocked. Each is surfaced immediately, with the evidence to decide. Agent and tooling failures are the factory's to diagnose and retry; they never become owner tasks.

**Visibility:** agents run as live, watchable sessions, never headless. The owner can see every project in flight as a tree rooted at its intake agent, which stays for the life of the project, with each agent nested under the one that started it and openable live at any level. What needs the owner is recorded on the issue first and shown grouped by project. The view is a disposable projection; GitHub Issues remain the truth.

## Hard rules

- **GitHub Issues is the only source of truth.** Runners, boards and sessions are disposable.
- **Done means evidence from the real running build** against a fixed destination checklist (Steam by default). Compile success and model prose don't count, and agents cannot change, reword or skip checklist items.
- **Gates fail closed.** A missing, invalid or rule-breaking result fails, and agents never weaken tests or checks to get past one.

## When goals conflict

A smaller project that meets the destination beats a larger one that doesn't. Predictable and auditable beats clever. Keep the machinery small. The owner's preferences override defaults; evidence overrides an agent's confidence.
