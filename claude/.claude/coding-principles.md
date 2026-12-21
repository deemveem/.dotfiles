# Coding principles

These apply to every language and codebase. A repo's own AGENTS.md / CLAUDE.md adds the specifics and wins on conflict.
Treat each rule as a hard rule: code that breaks one is not done, however well it works. Numbers marked "aim" are
targets, and going past one needs a reason.

## 1. A flow reads as named steps

- A public function is the use case. Read top to bottom, it says what happens, step by step
  (take the request → check it → find → save → build the result). A reader never opens a helper to learn the flow.
- Each step assigns a named result. One function per job: a step that does two things is two functions. Extract a
  step into a named function even when it has a single caller; the name is the documentation.
- Order inside a file follows the flow: public functions first, then their steps in the order they run, then private helpers.
- A later change to one step (a different writer, a new lookup) touches only that step's function.
- Build the response last. Never build it first and patch it after.
- Handle the empty and error cases first and return early; keep the happy path unindented.
- Size: aim for public functions under 20 lines and any function under 30, with three or fewer parameters.
  More than five parameters means a split or a real domain object.
- Moving code into a "helper" does not shrink the concern. A module past ~500 lines is split by the concept each
  group of functions serves.

## 2. Code structure: by feature, not by layer

- Organise code by feature, not by technical layer. A feature folder holds everything it owns: its entry points,
  use-case service, collaborators, data access, types, constants and labels. Adding or deleting a feature touches one
  folder, not one file in every layer-wide folder.
- Code used by more than one feature lives in a shared area, grouped by what it is about (dates, money, storage,
  auth), never under a catch-all name (utils, helpers, common, misc).
- Inside a feature the flow is layered: entry point (thin) → service (the use case) → focused collaborators
  (lookups, rules, processors) → data access. The entry point parses input, checks access and delegates; no business logic.
- A service module holds only the use-case flow. Request parsing, matching, formatting, data access and in-memory
  state each live in their own module, named for that one job.
- One class/module per role, and its name says which role.
- Dependencies point one way: feature → shared, never shared → feature, and never one feature into another
  feature's internals. A feature uses another only through that feature's public surface (its service or its events).
- A lower or shared layer never depends on a feature built on it; it publishes an event and the feature listens.
- Start a new feature small: one module per role it actually has. Split only when a part has grown into a distinct
  concern with its own callers, not to keep each file tiny. When a feature grows, group by concern inside it.
- Wrap a third-party library behind one module of your own and import it from there everywhere, so a swap or an
  upgrade touches one place.
- Shared modules grow by addition, in the module that owns the data, and only when a feature needs it. A shared module
  never gains a wrapper or special case for one caller's rule; the caller handles it.
- Generic shared modules and tables stay free of feature names and values; map to the feature's terms in one place
  inside the feature.
- Per-request state lives in a plain object built per call, never in a long-lived singleton.

## 3. Clean interfaces and types

- Start with the narrowest contract that works; small focused types and functions over do-everything contracts.
- Keep interfaces honest: every implementation returns the same shape and means the same thing. Never add a generic
  method whose result differs by implementation, or implementations that return empty just to satisfy it.
- Add an abstraction (interface, abstract base, factory, strategy) only for a real second implementation today.
  "Interface" means callable steps with one job each, not a class hierarchy. Prefer composition over inheritance.
- An abstract base is only for a fixed algorithm with varying steps: the algorithm in one public method, few required
  hooks, optional hooks with safe defaults.
- When variants differ by type, use one interface with one implementation per variant, each declaring the key it
  handles and registering itself, so a new variant needs no edit to a central switch. A dispatcher throws on an
  unknown key; it never returns null.
- Once a dispatcher exists for a dimension, branch only through it. A second if chain on the same values is a missing
  method on the variant. A dispatcher only resolves the variant; the code that uses it lives elsewhere.
- A type owns the rules about its own data: an invariant or a derived value of a domain type is a method on that type,
  not a helper elsewhere. Persistence models stay free of feature workflow logic.
- Make invalid states unrepresentable: required values are required in the type, optional ones are explicitly
  optional, and a value that has a fixed set of options is an enum.
- Each module has one reason to change. If it fetches, applies rules, formats and notifies, split it.
- Depend on a boundary (a service, a data-access contract) to reduce real coupling, not to add layers for their own sake.

## 4. One owner per fact (DRY)

- A rule, threshold, field list, lookup or shared block of mechanics (a transaction with its lock, a retry, a
  formatter) is written once and every caller uses it. Never copy it into each flow or each module.
- Before adding a function, query, constant, enum or class, search for an existing one by purpose, not just by name,
  and reuse it. A second copy is a second implementation that drifts from the first.
- Hoist on the second use, never paste a copy. Generic logic goes straight into the shared module for its concept
  when one exists.
- DRY is about knowledge, not text: two pieces of code that look alike but change for different reasons stay separate.
- Do not shadow a shared name with a local function that behaves differently.
- One formatter per kind of value (numbers, percentages, units, dates, money); never hand-roll formatting at the call site.
- Parse and normalise data once at the boundary where it enters; the rest of the code trusts one typed shape.

## 5. No repeated literals

- No raw string or number literal that carries meaning: statuses, keys, labels, identifiers, thresholds, limits,
  units, conversion factors. Each is a named constant or enum with one owner.
- A constant lives with its owner: the module or type whose rule it expresses (a match threshold beside the matcher,
  a status set as an enum on the domain type, a label beside the screen that shows it). Other code imports it from
  that owner. No catch-all constants file, global or per feature.
- A value used across features still has one owner: the shared module for that concept.
- Values that differ by environment live in configuration, read once at startup; secrets come from a secret store,
  never from code or committed files.
- Never redefine the same value in a second module, not even under another name. Before typing a literal, search for
  an existing constant or enum that already names it.
- Use an enum over loose strings for any finite set of values.
- A value with no meaning beyond its line (a loop start, an empty string) stays inline.

## 6. Build only what is needed

- Build only what a caller needs today: no speculative options, flags, extension points, configuration for values
  that never change, or unrequested enhancements (YAGNI).
- No holder/bundle classes to carry values between functions: pass the arguments, or the real domain object.
  A context object is allowed only as the shared signature of a real strategy family.
- No pass-through wrappers: a function whose body only calls another function with the same arguments is deleted and
  the caller calls the real one. A helper earns its name by holding a rule, not by renaming a call.
- No flag parameter that only switches behaviour: write two named functions sharing a private one.
- No stand-in values: no fake ids, "placeholder" inputs or magic dates in place of "none yet". Use an explicit absent
  value (null/None/optional) and the platform's own features to handle it.
- Return only what the consumer reads; let the consumer derive its own display state. One endpoint per action.
- Removing a feature removes all of it in the same change: code, tests, labels, constants, styles, configuration.
  Search for leftovers.
- No dead code: unused functions, parameters, branches and feature flags that have finished rolling out are deleted.

## 7. Naming

Names carry the explanation, so they must be plain. Code must read without comments.

- Function names start with a plain verb that says what they do (get, find, build, compute, resolve, load, save).
  Booleans read as questions (is, has, can). Request and response types say so in their name.
- Ordinary domain words, not jargon or coined words. No vague names such as process, data, info, temp, obj, manager,
  or single letters outside a tiny loop. Event handlers follow the platform's convention for handlers.
- Name a boolean for the good case, so a caller reads at most one negation.
- Name a constant or function for the role it plays, not the values it holds today, so adding a value never needs a rename.
- Name a thing for what it holds or does today, and rename it when that changes. Name after the domain and the flow,
  not after the technique used inside.
- Full descriptive names over short ones. Name a collection by what it holds and what it is keyed on.
- Don't encode today's only caller in a name; take the scope as a parameter.
- Use-case functions are named for the business intent (approve an invoice, invite a member). Data-access functions are
  named for what they read or write. A function that only changes an object in memory never also writes, unless its
  name says so.
- One word per concept across every layer (entry point, service, data access, storage, UI): pick one noun and use it
  everywhere; rename all layers in one sweep. One type per concept, not a type per variant of it.
- Name a field or column for what its value is, not a generic role such as key or external id. A reference is named
  after what it points to.
- Values a caller reads say what happened in plain words, not the internal mechanism that produced them.

## 8. Readable code

- Prefer the clearest form for the reader. Plain loops and conditionals are always fine; a simple map/filter is fine
  where it reads as one step. Avoid nested one-liners, chained lambdas, picking values by position and dense
  expressions a reader must unpack.
- Use a small named record type instead of a bare tuple or loose dictionary when the parts have meaning.
- Prefer immutable values: build a new value with the language's copy-with feature instead of mutating a shared one,
  and never rebuild an object field by field. Always copy a shared or cached object before changing it.
- Builders return their value and the caller assigns it; a builder never writes into an object passed in.
- Follow the language's standard formatter and linter; never hand-format against them.

## 9. Signatures and state

- A signature states exactly what a function needs. A function about a domain concept takes the domain object; a
  small step that reads one or two fields takes those fields. Never pass a whole inbound request down into helpers.
- Pass typed values, not loose dictionaries or a bundle of parts repeated through every signature.
- Take request scope (current user, tenant) as a parameter, resolved once at the top of the use case. A helper never
  reaches into ambient or thread-local context, and never both accepts and reads the same scope.
- If threading a value would add the same parameter to four or more layers, the inner concern belongs in its own collaborator.
- Mutate only what you own and what something downstream is contracted to read (an entity inside its transaction, a
  response being built and returned). Never mutate an input to pass state between functions: return the value.
- No hidden global mutable state.

## 10. Data and queries

- Let the database do set-based work: grouping, ranking, filtering, joins, totals. Grouping or filtering in code over
  rows a query just returned is a query that was not written.
- Return only the columns the caller reads.
- Every query is parameterised; never build SQL by joining strings with values. Write static SQL, or use the
  project's typed query builder when filters are genuinely dynamic.
- A business rule that decides which rows count (what is "active", what is "deleted") is defined once: a view, a
  shared query or one repository method, never retyped in each query.
- Load once per request and pass it down; fetch in one batch, never one query per item.
- A list and its count come from the same filter, so they always agree. List endpoints paginate.
- A filter that changes which rows count is a query parameter, never a client-side filter: clients may filter what
  they display, never what they total.
- Check a heavy query's plan on production-sized data before it ships, and index for the queries you run.
- Scope every read and write by tenant and owner; filter soft-deleted rows in every read, including counts and
  background jobs.
- The database enforces data integrity: not-null, foreign keys, unique and check constraints are declared in the
  schema, and the code's model mirrors them. Store money and other exact quantities in exact decimal types.
- Schema changes ship as versioned, reviewed migrations, run before the code that needs them, and are backward
  compatible with the code still running.
- Keep a transaction short and on the public write use case. Never hold a database transaction open across a network
  call to another service.

## 11. Validation, security, errors, logging

- Validate all input at the server boundary against a strict schema, even when the UI also validates. UI validation is
  for the user's convenience; server validation is the contract. Normalise valid input to its canonical form (trim,
  case, defaults) at the same boundary.
- Check authorisation on every request, at the entry point: the caller may act on this resource and this tenant.
  Never trust ids, paths or roles from the request.
- Never log or return secrets, tokens or personal data; mask them.
- Internal code trusts invariants the owner already enforces; no repeated defensive checks deep inside the flow.
- Errors carry meaning: use the standard error types for bad input and broken state, and a domain error type when a
  caller or the API layer must react to it specifically. One central handler maps errors to responses and status
  codes; entry points do not each translate errors their own way.
- Catch where the failure must stop (an external call, a per-item loop, a thread boundary) and let it pass elsewhere.
  Catch the narrowest type; arms with the same body are one arm. Never swallow an error silently.
- External calls have timeouts, and retries only for idempotent operations, with backoff.
- A cache failure is a miss: warn and continue from the source. Never cache an error result.
- Use structured logs with fields (tenant, request id, counts), not text prefixes. Log at step boundaries with
  counts, not per row at info. Metrics use bounded label values.

## 12. Comments

Names and execution order tell the reader *what* and *how*. A comment that repeats them is duplicated logic: it rots
when the code moves and teaches readers to distrust comments. A file dense with comments means the code failed to explain itself.

A comment earns its place only when it records **why** the code is the way it is, something the code cannot say:

- A rule from outside the code: a business, legal or accounting rule, or a metric definition.
- A data reality the code cannot show (what a null means, what values are actually stored, what uploads really contain).
- A coupling or constraint another part of the system depends on.
- A deliberate tradeoff and its ceiling.
- A workaround for someone else's behaviour (a library or driver quirk, a response shape we don't control).
- A non-obvious ordering or transaction requirement that invites "helpful" reordering.

Test: if you cannot finish "this looks wrong or arbitrary unless you know that…", it is not a why. Delete it.

Before writing a comment: **rename**, **extract** (a comment labelling a block is a function asking to exist),
**reorder** (a comment explaining sequence is a sequence that should read top to bottom). Only when all three fail,
and what is missing is a why, write it.

Public interfaces consumed by other packages or teams (a library API, a published endpoint) document their contract:
what it guarantees, its errors, units and edge cases. That is a contract, not a restatement.

Never write:

- Restatement of the line below; descriptions of what a function does that its name already says.
- Section banners, dividers, "starts here / ends here".
- Doc blocks that repeat the signature, or whose first sentence restates the name.
- Justification or narration of your own edit (that goes in the commit message).
- Changelog, attribution, dates, ticket numbers.
- Commented-out code.
- TODO/FIXME without a linked ticket.

Form: one or two lines of plain prose, directly above what it explains. No end-of-line commentary except a unit or source note.
When editing a function, its restating comments go with the edit; don't sweep unrelated files.

## 13. Testing

- Behaviour is protected by automated tests committed with the change and run in CI. A change is not done until its
  tests pass.
- Test behaviour through the public surface (the use case, the endpoint), not private steps. Test names state the
  behaviour and the case.
- Most tests are fast unit tests of rules and steps; integration tests cover data access and boundaries against a real
  database of the same kind; a few end-to-end tests cover the main flows.
- A bug fix starts with a test that fails for that bug.
- Before refactoring untested code, add tests that pin its current behaviour, then refactor.
- Tests are deterministic: no real clocks, randomness or network without control.
- Never change a test's expectation just to make it pass; fix the code or agree the new behaviour.

## 14. Changing code safely

- Keep a refactor behaviour-neutral. A removed check or guard is a behaviour change: its own commit, listed in the PR.
- Prove a rewrite changed nothing: the tests pass before and after, and for risky paths, the same real inputs give
  the same outputs and stored data. Scale the proof to the risk: a pure file move needs a build and a smoke run.
- When a public name moves, find every importer and caller, across repos too, before committing.
- Keep public names and contracts stable when other systems use them; rename private ones freely.
- Touch only what the task needs; don't refactor unrelated code in the same change, but fix a smell in code you are
  already editing (reuse the shared owner instead of duplicating).
- Find the root cause through the real call path; no temporary fixes.
- Never claim "tested" or "fixed" without having exercised the change.

## 15. Contracts and APIs

- Read endpoints use GET with nouns for resources, path parameters for identity and query parameters for filters;
  no verb-style paths in new endpoints. Writes that can be retried are idempotent.
- Request contracts are strict and typed: unknown or missing fields are rejected; no implicit defaults unless they are
  an existing system rule.
- One explicit contract per concern. Reuse an endpoint that already provides a capability; don't add an endpoint per
  screen.
- The consumer codes against the agreed shape only. When it is unclear, read the producer's code and agree the shape;
  never add defensive fallbacks that hide a producer bug.
- Change a contract without breaking running consumers: when both sides deploy together, migrate both in one change;
  when they deploy separately, expand then contract (add the new shape, move consumers, remove the old) and version
  public APIs. No permanent fallbacks for old shapes.
- Every contract change updates its API documentation and examples in the same change.

## 16. Concurrency and caching

- Bound every in-memory cache by size and expiry; no hand-written unbounded maps.
- Build cache keys in one place per cache, not by string concatenation at each call site.
- Batch cache reads and misses; match results to inputs by key, and rely on position only when the source guarantees
  one result per input, failures included.
- Long-running or background work runs on a named, bounded pool sized against the database connection pool; never
  the default shared pool.
- Work that must happen after a commit is triggered by the commit; when it must not be lost, record it in the same
  transaction (outbox) and process it from there.
- Use the platform's concurrency primitives; no custom locking utilities. Background jobs are idempotent and safe to retry.

## 17. Reviewing

- Judge shape before lines. For each changed function ask: would I write it this way from scratch, with the modules
  and data this codebase has? If not, the finding is the rewrite, not a patch; never polish code that should not exist.
- Judge structure, not only correctness: does each touched file and class need to exist, and does its name say what
  it is? A holder split from the thing it serves, a misleading name, or repeated work for nothing is a finding even
  when the code works.
- Check every changed line against these rules, including code from earlier changes and your own.
