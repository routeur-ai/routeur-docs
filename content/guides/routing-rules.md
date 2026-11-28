---
title: Routing rules
description: How routing rules pick the upstream provider and model for each request.
section: Core concepts
prev:
  href: /guides/request-lifecycle
  label: Request lifecycle
next:
  href: /guides/dlp
  label: DLP
---

A routing rule maps a caller request to a concrete `(provider, model)` pair. Rules are sorted by priority and evaluated in order; the first matching rule wins. If no rule matches, routeur.ai falls back to its built-in default for the requested alias.

## Evaluation order

1. Filter to enabled rules that are in scope for the calling key's workspace and project.
2. Sort by `priority` **ascending — the lowest number is evaluated first.** The built-in default rule sits at `1000`, so a rule you want to win should use a number below it.
3. Evaluate `match` against the request. A rule is made of one or more checks: every condition inside a check must hold, and any one check holding is enough. An empty `match` is a catch-all. First hit wins.
4. Apply the rule's `action`; record `route_reason: "rule:<slug>"`.

## Example rule

Pin every request that asked for the alias `demo-premium` to `openai/gpt-4o`.

:::code label="rule definition"
```json
{
  "name":        "premium_demo",
  "priority":    100,
  "enabled":     true,
  "action_kind": "pin",
  "match": { "requested_model": "demo-premium" },
  "action": {
    "provider": "openai",
    "model":    "gpt-4o"
  }
}
```
:::

## Rule fields

:::params
- name: name
  type: string
  required: true
  desc: Human identifier for the rule. Trace metadata carries the rule's slug as `rule:<slug>`.
- name: priority
  type: integer
  desc: "0–9999. **Lower evaluates first.** The default rule sits at 1000. Ties broken by insertion order."
- name: action_kind
  type: "pin | auto | failover"
  desc: "`pin` sends to a fixed pair. `auto` defers to routeur.ai's automatic picker. `failover` tries an ordered or raced list of targets."
- name: match.requested_model
  type: string
  desc: Exact match against the caller's `model` field.
- name: match.min_input_tokens
  type: integer
  desc: Matches only when the estimated input token count is at or above this.
- name: match.contains_image
  type: boolean
  desc: Matches on whether the request carries image content.
- name: match.prompt_contains
  type: string
  desc: Matches when any message, or any tool-call argument, contains this text. Case is ignored.
- name: match.prompt_pattern
  type: string
  desc: Matches when any message, or any tool-call argument, matches this regular expression.
- name: match.conditions
  type: array
  desc: Up to 10 conditions, each with a `field`, an `op`, a `value` and, for headers only, a `name`. All must hold. See [Conditions](#conditions).
- name: match.expr
  type: string
  desc: A CEL expression of up to 4,000 characters that must evaluate to true. See [Custom expressions](#custom-expressions).
- name: match.any_of
  type: array
  desc: Up to 10 checks, each holding the same keys as `match`. At least one must hold.
- name: action.provider
  type: string
  desc: "Upstream provider identifier — the key in the provider catalogue, e.g. `openai`, `anthropic`, `google`."
- name: action.model
  type: string
  desc: Concrete upstream model id.
:::

## Conditions

Each check holds conditions of the form field, operator, value.
Conditions in one check are AND-ed; checks are OR-ed.
Text operators ignore case, except where a field says otherwise below.
Sizes count characters (Unicode code points), not tokens.

### Messages

Message conditions read the text routeur.ai sends upstream, which is after DLP and prompt shields have run.
If a DLP policy redacts or tokenizes the text a rule looks for, that rule never fires.
Match on headers or request parameters instead, or on the replacement text.

Rules read the first 64 KiB of the latest user message and of each message, and the first 128 KiB of the joined System prompt and Any message text.
Text past that is not seen, so "not contains" can hold for text that appears later in a very long prompt.
Lengths still count all of the text.

:::params
- name: Latest user message
  type: "contains, not contains, starts with, matches"
  desc: "Reads `messages[last role=user].content`. Text parts are joined with a newline. Empty when there is no user message."
- name: System prompt
  type: "contains, not contains, matches, present, absent"
  desc: "Reads `messages[role=system|developer].content`. Every `system` and `developer` message is joined with a newline."
- name: Any message
  type: "contains, not contains, matches"
  desc: "Reads `messages[].content` for every role. Tool-call arguments are not included."
:::

### Size

:::params
- name: Latest user message length
  type: "greater than, less than"
  desc: "Characters in `messages[last role=user].content`."
- name: Whole conversation length
  type: "greater than, less than"
  desc: "Characters in `messages[].content`."
- name: Number of messages
  type: "greater than, less than"
  desc: "The length of `messages`."
:::

### Topic

The topic is what the automatic router's classifier decides about the prompt.
It compares with `equals` or `not equals`, and the value is one of:

- `coding` for programming and code review.
- `reasoning` for multi-step logic, maths and analysis.
- `long_context` for large inputs, including any prompt long enough to be treated as one.
- `general` for everything else.
- `flagged` for a prompt the classifier gates as sensitive.

### Request parameters

:::params
- name: Model
  type: "equals, in, starts with"
  desc: "Reads `model`, after any `Routeur-Model` override. Compared exactly, so case matters."
- name: Streaming
  type: equals
  desc: "Reads `stream`, true or false."
- name: Tools
  type: "present, absent, includes"
  desc: "Reads `tools[].function.name`, the names of the tools the request offers. `includes` is an exact name."
- name: Response format
  type: equals
  desc: "Reads `response_format.type`: `text`, `json_object` or `json_schema`. Absent when the request sets none."
- name: Max output tokens
  type: "greater than, less than"
  desc: "Reads `max_completion_tokens` when present, otherwise `max_tokens`. Absent when neither is set."
- name: Temperature
  type: "greater than, less than"
  desc: "Reads `temperature`, 0 to 2. Absent when the request sets none."
- name: End-user id
  type: "equals, in, starts with"
  desc: "Reads `user`. Compared exactly. Absent when empty."
:::

Request parameters are read as the caller sent them; DLP does not change them.

### Headers

The Header field takes a header name and compares its value with `equals`, `contains`, `matches`, `present` or `absent`.
Write the name in lower case, for example `x-team`; `equals` compares the value exactly.
Several values of one header are joined with a comma and a space.
Credential headers are never visible to a rule: `authorization`, `proxy-authorization`, `cookie`, `x-api-key`, `api-key`, `x-goog-api-key`, and any header whose name contains `auth`, `token`, `secret`, `key`, `cookie`, `session`, `signature` or `password` (for example `x-auth-token` or `x-session-id`).
A condition on one of these headers is refused when you save.
Headers are read as sent; DLP does not change them.

### Older prompt conditions

Rules created before conditions existed may carry a "prompt contains" or "prompt matches" condition.
These keep working and read every message plus any tool-call arguments.

## Custom expressions

When a field and an operator are not enough, a check can hold a custom expression written in [CEL](https://cel.dev).
It must return true or false.
Each check holds at most one expression, and it is AND-ed with that check's other conditions.
An expression that errors while evaluating counts as no match.

Variables:

:::params
- name: latest_user_message
  type: string
  desc: Text of the last user message, empty when there is none.
- name: system_prompt
  type: string
  desc: Text of every system and developer message.
- name: any_message
  type: string
  desc: Text of every message, joined with a newline.
- name: messages
  type: "list of {role, content}"
  desc: Every message, with its text as `content`.
- name: latest_user_message_length
  type: int
  desc: Characters in `latest_user_message`.
- name: conversation_length
  type: int
  desc: Characters in every message's text, all of it, even past the 128 KiB `any_message` holds.
- name: message_count
  type: int
  desc: Number of messages.
- name: topic
  type: string
  desc: "`coding`, `reasoning`, `long_context`, `general` or `flagged`."
- name: request.model
  type: string
  desc: The requested model, after any `Routeur-Model` override.
- name: request.user
  type: string
  desc: The end-user id. `has(request.user)` is false when empty.
- name: request.stream
  type: bool
  desc: Whether the response is streamed.
- name: request.max_tokens
  type: int
  desc: "`max_completion_tokens` when present, else `max_tokens`. `has()` is false when neither is set."
- name: request.temperature
  type: double
  desc: The sampling temperature. `has()` is false when unset.
- name: request.tools
  type: "list of string"
  desc: Names of the tools offered.
- name: request.response_format
  type: map
  desc: "The `response_format` object, for example `request.response_format.type`. Empty when unset."
- name: request.headers
  type: "map of string"
  desc: "Headers by lower-case name, credential headers removed (see [Headers](#headers)). Test for one with `\"x-team\" in request.headers`."
- name: request.extra
  type: map
  desc: "Top-level request fields routeur.ai does not model, such as `metadata`. Values over 8 KiB and fields named like credentials (as for headers) are left out."
:::

Message text is the text after DLP and prompt shields, as in [Messages](#messages).

Functions: `containsI(a, b)`, `startsWithI(a, b)` and `equalsI(a, b)` are case-insensitive versions of the string tests.
CEL's own `contains`, `startsWith`, `endsWith` and `matches` compare case-sensitively; `matches` uses RE2.

Limits:

- An expression is at most 4,000 characters.
- A check holds at most 10 conditions.
- An `in` condition lists 1 to 20 values, and each text value is at most 200 characters.
- A regular expression is at most 500 characters, and compiles to at most 128 steps. Large counted repeats such as `.{0,100}` cost the most; a pattern over the limit is refused when you save.
- In an expression, the pattern given to `matches` must be a string literal.
- Rules read at most 64 KiB of one message and 128 KiB of joined text, as in [Messages](#messages).
- Evaluation has a cost budget; an expression that is too expensive is refused when you save.

Examples:

```text
// Long coding questions
topic == "coding" && latest_user_message_length > 2000

// Requests from one team that do not come from staging models
"x-team" in request.headers && request.headers["x-team"] == "data"
  && !request.model.startsWith("staging-")

// Mentions a customer name in any message, ignoring case
containsI(any_message, "acme")
```

Expressions are checked when you save the rule, and the error shows the line and column.

## Rules that are not running

A rule shows **Not running** when the gateway cannot use it, with the reason on the rule.
That happens when a condition or expression no longer compiles, for example a field the running gateway does not know yet.
A rule that is not running never matches; it does not fall back to matching everything.
Open the rule, fix or remove the condition named in the reason, and save.

## Per-request overrides

Two headers let a single request bypass rule evaluation:

- `Routeur-Provider` — forces the provider.
- `Routeur-Model` — forces the model id.

Overrides still run through DLP, prompt shields and output moderation.

## Failover rules

An `action_kind: "failover"` rule carries an ordered `targets` list plus a
`strategy` (`sequential` or `race`), an `on_error` policy and `max_parallel`.
`sequential` tries each target in turn until one succeeds; `race` dispatches in
parallel and takes the first healthy response.
