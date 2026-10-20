# Decisions

Each decision has a stable slug that issues and code comments use to refer to it. Entries state the current choice, its source and the rationale or rejected alternatives that still matter. Known gaps and deferred choices stay explicit; completed rollout history does not belong here.

"Axlog" marks a decision by the project's owner; "orchestrator" marks one made by the agent running the build, which stands until Axlog reverses it. The current contribution rules live in the root `AGENTS.md`; these pages explain the decisions behind them. See [`agents-md-holds-the-rules`](Decisions-Code-and-tooling#agents-md-holds-the-rules) for the current rules and retired guidance.

Paths are relative to `apps/web/` unless they name a root file ([`monorepo-layout`](Decisions-Code-and-tooling#monorepo-layout)). Link to a decision as `[slug](Decisions-<Section>#slug)`; issues and code comments may name the slug alone.

## [Product](Decisions-Product)

- [`manual-only`](Decisions-Product#manual-only)
- [`manual-via-git-clone`](Decisions-Product#manual-via-git-clone)
- [`latest-stable-manual`](Decisions-Product#latest-stable-manual)
- [`keyword-search-agentic`](Decisions-Product#keyword-search-agentic)
- [`project-memory-shared-text`](Decisions-Product#project-memory-shared-text)
- [`use-case-behavior-rulings`](Decisions-Product#use-case-behavior-rulings)
- [`project-interview-rulings`](Decisions-Product#project-interview-rulings)
- [`haiku-chat-names`](Decisions-Product#haiku-chat-names)
- [`working-notes-quiet`](Decisions-Product#working-notes-quiet)
- [`central-chat`](Decisions-Product#central-chat)
- [`not-found-is-200`](Decisions-Product#not-found-is-200)

## [Personas](Decisions-Personas)

- [`persona-spoof-names`](Decisions-Personas#persona-spoof-names)
- [`personas-as-text`](Decisions-Personas#personas-as-text)
- [`personas-and-prompts-rulings`](Decisions-Personas#personas-and-prompts-rulings)
- [`no-banned-lists`](Decisions-Personas#no-banned-lists)
- [`name-placeholder`](Decisions-Personas#name-placeholder)
- [`buddies-schema-rename`](Decisions-Personas#buddies-schema-rename)

## [Claude](Decisions-Claude)

- [`claude-via-ai-sdk`](Decisions-Claude#claude-via-ai-sdk)
- [`anthropic-prompt-caching`](Decisions-Claude#anthropic-prompt-caching)

## [Accounts](Decisions-Accounts)

- [`admin-email-invitations`](Decisions-Accounts#admin-email-invitations)
- [`passphrase-gated-email-sign-in`](Decisions-Accounts#passphrase-gated-email-sign-in)
- [`resend-for-email`](Decisions-Accounts#resend-for-email)
- [`private-user-data`](Decisions-Accounts#private-user-data)
- [`claude-spend-quota`](Decisions-Accounts#claude-spend-quota)
- [`release-workflow`](Decisions-Accounts#release-workflow)
- [`integration-branch`](Decisions-Accounts#integration-branch)

## [Site and UI](Decisions-Site-and-UI)

- [`suspense-via-segment-conventions`](Decisions-Site-and-UI#suspense-via-segment-conventions)
- [`header-links-slot`](Decisions-Site-and-UI#header-links-slot)
- [`chat-ui-assistant-ui`](Decisions-Site-and-UI#chat-ui-assistant-ui)
- [`adopt-radix-ui`](Decisions-Site-and-UI#adopt-radix-ui)
- [`chat-ui-flags-and-mobile`](Decisions-Site-and-UI#chat-ui-flags-and-mobile)
- [`chat-project-filter-contract`](Decisions-Site-and-UI#chat-project-filter-contract)
- [`reload-during-reply-known-gap`](Decisions-Site-and-UI#reload-during-reply-known-gap)
- [`site-themes`](Decisions-Site-and-UI#site-themes)
- [`theme-spacing-token`](Decisions-Site-and-UI#theme-spacing-token)
- [`theme-heading-sizes`](Decisions-Site-and-UI#theme-heading-sizes)
- [`fixed-width-times`](Decisions-Site-and-UI#fixed-width-times)

## [Code and tooling](Decisions-Code-and-tooling)

- [`test-code-in-test`](Decisions-Code-and-tooling#test-code-in-test)
- [`agents-md-holds-the-rules`](Decisions-Code-and-tooling#agents-md-holds-the-rules)
- [`practices-cover-all-code`](Decisions-Code-and-tooling#practices-cover-all-code)
- [`aposd-and-strict-typing`](Decisions-Code-and-tooling#aposd-and-strict-typing)
- [`biome-for-lint-and-format`](Decisions-Code-and-tooling#biome-for-lint-and-format)
- [`biome-infos-fail`](Decisions-Code-and-tooling#biome-infos-fail)
- [`biome-config-authoritative`](Decisions-Code-and-tooling#biome-config-authoritative)
- [`biome-drizzle-meta-exclusion`](Decisions-Code-and-tooling#biome-drizzle-meta-exclusion)
- [`best-practice-over-lint`](Decisions-Code-and-tooling#best-practice-over-lint)
- [`biome-css-class-rules`](Decisions-Code-and-tooling#biome-css-class-rules)
- [`use-cases-drive-tests`](Decisions-Code-and-tooling#use-cases-drive-tests)
- [`e2e-visual-and-auth-only`](Decisions-Code-and-tooling#e2e-visual-and-auth-only)
- [`tests-pin-promised-behaviour`](https://github.com/axolotl-logic-io/ecosystem/wiki/Decisions-Code-and-tooling#tests-pin-promised-behaviour) (ecosystem)
- [`e2e-test-database-speed`](Decisions-Code-and-tooling#e2e-test-database-speed)
- [`flakes-are-failures`](Decisions-Code-and-tooling#flakes-are-failures)
- [`web-tests-under-load`](Decisions-Code-and-tooling#web-tests-under-load)
- [`pipeline-tests-bounded`](https://github.com/axolotl-logic-io/ecosystem/wiki/Decisions-Code-and-tooling#pipeline-tests-bounded) (ecosystem)
- [`browser-deps-prebundled`](Decisions-Code-and-tooling#browser-deps-prebundled)
- [`served-syntax-check`](Decisions-Code-and-tooling#served-syntax-check)
- [`biome-overload-false-positive`](Decisions-Code-and-tooling#biome-overload-false-positive)
- [`gitguardian-false-positive`](Decisions-Code-and-tooling#gitguardian-false-positive)
- [`monorepo-layout`](Decisions-Code-and-tooling#monorepo-layout)
- [`sandbox-ready-jobs`](https://github.com/axolotl-logic-io/ecosystem/wiki/Decisions-Code-and-tooling#sandbox-ready-jobs) (ecosystem)
