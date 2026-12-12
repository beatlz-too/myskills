# Layer skills — stack-neutral spec

Source for `.agents/skills/<layer>/SKILL.md` in a new project (step 6.4 of `SKILL.md`). For each
layer: copy the frontmatter, fill `__PROJECT__`, rewrite the location in the stack's paths and
naming case, keep the rules and checklist, and add a **Shape** section with a short code block in
the project's language implementing the example. Every skill ends with these shared conventions:

> **Conventions that hold in every layer:** no source file over 150 lines, split by
> responsibility · objects (or named arguments) in, objects out · one public unit per file · take
> inputs, return outputs — only the config module reads the environment · composition over
> inheritance · tests only when the user asks (`AGENTS.md`, Tests), beside their subject.

The running example is an order flow: `postOrder` endpoint → `placeOrder` handler →
`reserveStockService` + `chargePaymentService` → `insertOrderDbService`.

---

## endpoint

```yaml
name: endpoint
description: >
  Creates an endpoint in __PROJECT__'s layered architecture — the only place allowed to know a
  wire format. "Endpoint" means any way something outside talks to the project, not just HTTP: an
  HTTP route, a webhook, a WebSocket frame, an MCP tool call, a CLI invocation, a cron tick. Invoke
  when asked for a new endpoint, route or channel event, or when deciding how a payload becomes a
  plain object for a handler.
```

- **Location:** `<src>/endpoints/<channel>/<event>` (or the framework's route folder). The channel
  is the folder; only files under a channel import that channel's library.
- **May import:** handlers, utils, constants, types, its own channel's library. Never services.
- **Rules:** calls handlers, never services or DB services · no business logic — branching on
  transport state (missing field, bad auth) is its job, on domain state is not · owns four things:
  parse the payload, authorise the caller, invoke a handler, render the reply · passes a plain
  object down, never a request or library type · nothing imports an endpoint but the composition
  root · one endpoint per event or route.
- **Outbound is not an endpoint.** Calling a third-party API is a service. Direction decides the
  layer.
- **Shape example:** `postOrder` parses `itemId` (string) and `quantity` (number) from a JSON body,
  replies 400 on a bad field, calls `placeOrder`, replies 409 on `out_of_stock`, else `{ orderId }`.
- **Checklist:** under the endpoint layer · imports no service · passes primitives / plain objects ·
  holds no domain decision · wired only in the composition root · only if tests were asked for:
  a test faking the handler.

## handler

```yaml
name: handler
description: >
  Creates a handler in __PROJECT__'s layered architecture — the layer that decides what a flow
  does and orchestrates services, knowing nothing of the transport and nothing of the database.
  Invoke when asked for a new handler, when an endpoint has grown a decision, or when working out
  what a flow should return.
```

- **Location:** `<src>/handlers/<domain>/<verbThing>`.
- **May import:** handlers, services, utils, constants, types. Never DB services, endpoints or a
  transport library.
- **Rules:** never touches storage · never knows the transport — channel ids are opaque strings ·
  orchestrates, does not implement: an HTTP call, a regex over a payload or a query string is a
  service's job · may call other handlers · returns a plain result describing what happened
  (`{ status: 'placed', orderId }`), never a rendered reply · errors a caller can act on are
  returned, not thrown.
- **Shape example:** `placeOrder` calls `reserveStockService`; no reservation → `out_of_stock`;
  else `chargePaymentService` → `{ status: 'placed', orderId }`.
- **Checklist:** under the handler layer · no DB service import · no transport library, names no
  platform · every unit of real work is a service call · returns a plain result · only if tests
  were asked for: a test faking its services.

## service

```yaml
name: service
description: >
  Creates a service in __PROJECT__'s layered architecture — one thing done well for anybody,
  including every outbound HTTP call, subprocess spawn and model invocation. Invoke when asked for
  a new service, when pulling I/O out of a handler, or when deciding how a service takes its
  dependencies.
```

- **Location:** `<src>/services/<domain>/<verbThing>Service` (case per language). The `Service`
  suffix makes delegated work greppable and readable in a handler.
- **May import:** services, DB services, utils, constants, types. Never handlers or endpoints.
- **Rules:** one responsibility, stated without "and" · agnostic of the caller and the channel ·
  persistence through DB services, never the database directly · owns the outside world it names
  (third-party API, spawn, model run) · dependencies arrive as arguments — keys are parameters, the
  HTTP client is a parameter defaulting to the real one, no module-level singletons · may call
  other services, never upward · a live process is service work; a handler holds only an opaque
  session id, and the id→process registry is passed in.
- **Shape example:** `chargePaymentService({ reservation, apiKey, httpClient = default })` POSTs
  to `PAYMENTS_URL` with a bearer key, raises on a non-OK status, returns `{ orderId }`.
- **Checklist:** under the service layer · one sentence, no "and" · one object in, one out · no
  query and no database import · no transport type, no handler/endpoint import · reads no
  environment variable · only if tests were asked for: a test with a fake HTTP client.

## db-service

```yaml
name: db-service
description: >
  Creates a database service in __PROJECT__'s layered architecture — the only layer allowed to
  touch storage, and the home of every insert, query, update and delete. Invoke when asked for a
  new DB service, when persistence or a schema change is needed.
```

- **__PROJECT__ has no database yet.** Choosing one and adding its driver is a decision for the
  user. The rules hold whichever is chosen.
- **Location:** `<src>/services/db/<domain>/<verbEntity>DbService`.
- **May import:** utils, constants, types, and the shared connection. Nothing else.
- **Rules:** the only layer touching storage · called by services only · no business logic — writes
  what it is given, returns what it is asked for · returns plain typed rows, never a cursor or
  statement handle · one statement per file unless genuinely one transaction (say so in a comment)
  · bound parameters, always · reads no clock, generates no id, invents no default (`createdAt` is
  a parameter) · the connection is passed in or opened by one module that owns nothing else.
- **Shape:** none until a database is chosen.
- **Checklist:** under the DB layer · imports only utils/constants/types/connection · no rule
  anyone outside storage cares about · no clock, id or default · every value bound · plain objects
  out · only if tests were asked for: a test against a temporary store.

## util

```yaml
name: util
description: >
  Creates a util in __PROJECT__'s layered architecture — a pure function, agnostic of every
  domain and every caller. Invoke when asked for a new util or shared helper, or when deciding
  whether a helper is shared at all rather than private to its one caller.
```

- **Location:** `<src>/utils/<verbOrPredicate>`, flat, no domain subfolders.
- **May import:** utils, constants, types. Nothing else, ever.
- **Rules:** pure — no I/O, storage, filesystem, clock, randomness or environment; take the time as
  a parameter · knows no business domain · written for the second caller; one caller means a
  private function in that caller · objects in, objects out above one input; a genuine unary
  transform may take the value directly · report, don't throw, for input expected to be wrong:
  return a value-or-error result.
- **Shape example:** `isWithin({ value, min, max })` → boolean.
- **Checklist:** flat in utils · deterministic · has or will have more than one caller · only if
  tests were asked for: a test beside it.

## constant

```yaml
name: constant
description: >
  Creates a constant in __PROJECT__'s layered architecture — a value that is the same on every
  machine forever, holding no behaviour. Invoke when asked for a new constant, when a literal needs
  a home, or when deciding whether a value is a constant or configuration.
```

- **Location:** `<src>/constants/<domain>`, one file per domain, not per constant.
- **May import:** types. Nothing else.
- **Rules:** immutable (the language's freeze / `as const` / `Final`) · `SCREAMING_SNAKE_CASE` · no
  functions — a computing constant is a util · no configuration: anything that varies by
  environment or is secret is read by the config module and passed as an argument; an API URL is a
  constant, an API key never is.
- **Shape example:** `ORDER_STATUSES = ['pending', 'paid', 'shipped']` (immutable),
  `MAX_ITEMS_PER_ORDER = 50`.
- **Checklist:** grouped by domain · immutable, screaming snake case · no behaviour, no env value,
  no secret · imports only types.

## type

```yaml
name: type
description: >
  Creates a type in __PROJECT__'s layered architecture — a shared shape that crosses a layer
  boundary and holds no behaviour. Invoke when asked for a new type, when a shape is needed by more
  than one file, or when deciding between a union, an enum and a record/struct.
```

Skip this skill in a dynamically typed project with no type hints; otherwise:

- **Location:** `<src>/types/<domain>`.
- **May import:** types, and constants only to derive a type. No runtime import.
- **Rules:** no behaviour · prefer deriving a union from a constant over a separate enum when the
  language allows — one source of truth · shared shapes only; a type used by one file stays in it ·
  transport types live under the channel that owns them and are imported only by its endpoints ·
  compose shapes, don't inherit them.
- **Shape example:** `Order { id, itemId, quantity, status: OrderStatus, createdAt }` and
  `PlaceOrderResult = placed(orderId) | out_of_stock`.
- **Checklist:** grouped by domain · no behaviour, no value · unions from constants where possible
  · nothing used by only one file · no runtime import.
